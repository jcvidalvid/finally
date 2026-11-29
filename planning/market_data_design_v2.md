# Diseño Detallado del Backend de Datos de Mercado (v2)

> Documento de diseño para el agente de Backend/Datos de Mercado. Sustituye a `market_data_design.md` como referencia de implementación (ese archivo se conserva como histórico). Incorpora las decisiones de `PLAN.md` §6 y §10, y los hallazgos de `market_data_review.md`, `review.md`, `review_codex.md`, `review_claude.md`, `review_changes_codex.md` y `planning_review.md`.
>
> Idioma: prosa en español; código y nombres en inglés, comentarios en español, como el resto del proyecto.

---

## 1. Alcance y objetivos

El subsistema de datos de mercado produce precios para todos los tickers que hacen falta (watchlist ∪ posiciones abiertas) y los sirve a:

- la API REST (`/api/watchlist`, `/api/portfolio`, ejecución de operaciones);
- el stream SSE (`/api/stream/prices`), que empuja cambios a todos los navegadores conectados;
- el indicador de estado de conexión del encabezado.

Requisitos (de `PLAN.md`):

| # | Requisito | Dónde se cumple |
|---|---|---|
| R1 | Dos fuentes intercambiables: simulador GBM (por defecto) y Massive (si hay `MASSIVE_API_KEY`) | §4, §5, §6 |
| R2 | Una sola tarea de fondo por proceso; un solo punto de verdad para los precios | §3, §4 |
| R3 | Emitir solo cuando el precio cambia; el destello no se activa si no hay cambio | §3.2 |
| R4 | `timestamp` = hora de observación de la fuente, no de emisión | §3.1, §6.3 |
| R5 | Referencia para el % de cambio diario (`prevDay.c` en Massive; precio de arranque en el simulador) | §3.2, §5.4 |
| R6 | Estado de conexión verde/amarillo/rojo y marca de dato desactualizado a los 60 s | §3.3 |
| R7 | Validación de altas y compras sin precio en caché, con caché por ticker y `404` / `503` | §6.4, §8 |
| R8 | Sin fallbacks que presenten un cierre antiguo como precio actual | §6.2 |
| R9 | Nunca tumbar el bucle de fondo por un error de red, de JSON o de cuota | §4.1 |

---

## 2. Estructura de archivos

```
backend/app/market_data/
├── __init__.py
├── types.py            # PriceTick, Direction, LinkStatus, to_iso_utc()
├── errors.py           # UnknownTickerError (404), ProviderUnavailableError (503)
├── validation.py       # normalize_ticker() — formato 1-5 letras + sufijo .X
├── validator.py        # TickerValidator — caché por ticker de existencia remota
├── hub.py              # MarketDataHub: caché de precios + fan-out a suscriptores
├── health.py           # FeedHealth: estado de conexión y frescura
├── base.py             # MarketDataProvider (ABC con plantilla de bucle)
├── simulator_config.py # TickerConfig, DEFAULT_TICKERS, constantes GBM
├── correlation.py      # correlated_shocks()
├── simulator.py        # MarketSimulator
├── massive_parse.py    # parse_snapshot() — respuesta de Massive -> SnapshotPoint
├── massive_client.py   # MassiveMarketDataProvider
├── settings.py         # MarketDataSettings.from_env() — única lectura de entorno
├── factory.py          # build_provider()
└── runtime.py          # MarketData (agrupa hub, health, provider) para app.state

backend/app/routes/
└── stream.py           # GET /api/stream/prices
```

Eliminados respecto a la versión actual: `cache.py` (absorbido por `hub.py`), `wiring.py` (la función de una línea pasa a `hub`), `massive_config.py` (absorbido por `settings.py`).

---

## 3. Modelo de datos y estado

### 3.1 Tipos (`types.py`)

```python
# backend/app/market_data/types.py
from dataclasses import dataclass
from datetime import datetime, timezone
from enum import Enum


class Direction(str, Enum):
    UP = "up"
    DOWN = "down"
    FLAT = "flat"


class LinkStatus(str, Enum):
    CONNECTED = "connected"          # verde
    RECONNECTING = "reconnecting"    # amarillo
    DISCONNECTED = "disconnected"    # rojo


def to_iso_utc(epoch_seconds: float) -> str:
    """Epoch en segundos -> ISO 8601 UTC con milisegundos (p. ej. 2026-11-29T10:15:30.512+00:00)."""
    dt = datetime.fromtimestamp(epoch_seconds, tz=timezone.utc)
    return dt.isoformat(timespec="milliseconds")


@dataclass(frozen=True, slots=True)
class PriceTick:
    """Cambio de precio aceptado por el hub. Solo existe si el precio cambió (o es la primera observación)."""

    ticker: str
    price: float
    previous_price: float
    timestamp: str          # hora de OBSERVACIÓN de la fuente, ISO UTC
    direction: Direction

    def to_sse_dict(self) -> dict:
        return {
            "ticker": self.ticker,
            "price": self.price,
            "previous_price": self.previous_price,
            "timestamp": self.timestamp,
            "direction": self.direction.value,
        }
```

> **Decisión:** el campo se llama `previous_price`, como en `PLAN.md` §6 y `market_data_interface.md`. La versión actual usa `prev_price`; ver §10, punto 1.

### 3.2 Hub: caché y fan-out (`hub.py`)

El hub es el único dueño del estado de precios. Los providers no conocen suscriptores; el hub no conoce la fuente. Se elimina el `asyncio.Lock`: `ingest()` es síncrono y no hay `await` entre leer y escribir el estado, así que en asyncio de un solo hilo no hay condición de carrera. El lock de escritura de operaciones pertenece a la capa de cartera (`PLAN.md` §7), no aquí.

```python
# backend/app/market_data/hub.py
import asyncio
import math
from dataclasses import dataclass

from .types import Direction, PriceTick, to_iso_utc

PRICE_DECIMALS = 4
SUBSCRIBER_QUEUE_SIZE = 256


@dataclass(slots=True)
class TickerState:
    price: float
    previous_price: float
    timestamp: str                       # observación de la fuente, ISO UTC


class MarketDataHub:
    """Caché de último precio + referencia diaria + fan-out a colas SSE."""

    def __init__(self) -> None:
        self._state: dict[str, TickerState] = {}
        self._reference: dict[str, float] = {}           # cierre anterior / precio de arranque
        self._subscribers: set[asyncio.Queue[PriceTick | None]] = set()

    # ---- escritura (la llaman solo los providers) -------------------------

    def ingest(self, ticker: str, price: float, observed_epoch: float) -> PriceTick | None:
        """Acepta una observación. Devuelve el tick emitido, o None si no hubo cambio.

        Reglas:
        - precio no finito o <= 0 → se descarta (no es un dato válido);
        - primera observación → se emite con direction "flat" (el cliente necesita un precio);
        - mismo precio que el anterior → NO se emite (R3), pero el estado guarda la
          nueva marca temporal de observación;
        - precio distinto → se emite y se difunde.
        """
        if not math.isfinite(price) or price <= 0:
            return None

        price = round(price, PRICE_DECIMALS)
        timestamp = to_iso_utc(observed_epoch)
        current = self._state.get(ticker)

        if current is None:
            self._state[ticker] = TickerState(price, price, timestamp)
            tick = PriceTick(ticker, price, price, timestamp, Direction.FLAT)
            self._fanout(tick)
            return tick

        current.timestamp = timestamp
        if price == current.price:
            return None

        previous = current.price
        direction = Direction.UP if price > previous else Direction.DOWN
        current.previous_price = previous
        current.price = price
        tick = PriceTick(ticker, price, previous, timestamp, direction)
        self._fanout(tick)
        return tick

    def set_reference(self, ticker: str, reference_price: float) -> None:
        """Fija la base del % de cambio diario. Puede llamarse antes de la primera observación."""
        if math.isfinite(reference_price) and reference_price > 0:
            self._reference[ticker] = round(reference_price, PRICE_DECIMALS)

    def drop(self, ticker: str) -> None:
        """Olvida un ticker que ya no interesa a nadie (watchlist y sin posición)."""
        self._state.pop(ticker, None)
        self._reference.pop(ticker, None)

    # ---- lectura -----------------------------------------------------------

    def get(self, ticker: str) -> TickerState | None:
        return self._state.get(ticker)

    def reference(self, ticker: str) -> float | None:
        return self._reference.get(ticker)

    def snapshot(self, tickers: set[str]) -> list[dict]:
        """Último precio conocido de cada ticker pedido, en formato SSE, para el primer envío."""
        events = []
        for ticker in sorted(tickers):
            state = self._state.get(ticker)
            if state is None:
                continue
            events.append({
                "ticker": ticker,
                "price": state.price,
                "previous_price": state.price,
                "timestamp": state.timestamp,
                "direction": Direction.FLAT.value,
            })
        return events

    # ---- suscripción -------------------------------------------------------

    def subscribe(self) -> "asyncio.Queue[PriceTick | None]":
        q: asyncio.Queue[PriceTick | None] = asyncio.Queue(maxsize=SUBSCRIBER_QUEUE_SIZE)
        self._subscribers.add(q)
        return q

    def unsubscribe(self, q: "asyncio.Queue[PriceTick | None]") -> None:
        self._subscribers.discard(q)

    def _fanout(self, tick: PriceTick) -> None:
        """Entrega sin bloquear. Un cliente lento se desconecta con un centinela `None`.

        El centinela hace que su generador SSE termine; el EventSource del navegador
        reconecta solo y recibe el snapshot de nuevo. Así no queda un stream zombi.
        """
        slow: list[asyncio.Queue] = []
        for q in self._subscribers:
            try:
                q.put_nowait(tick)
            except asyncio.QueueFull:
                slow.append(q)
        for q in slow:
            self._subscribers.discard(q)
            while not q.empty():
                q.get_nowait()
            q.put_nowait(None)
```

### 3.3 Estado de conexión (`health.py`)

`FeedHealth` es independiente de la fuente: lo alimentan los providers y lo lee la API. Se usa un reloj inyectable para poder testear las transiciones sin esperar 60 segundos.

```python
# backend/app/market_data/health.py
import time
from typing import Callable

from .types import LinkStatus

STALE_AFTER_SECONDS = 60.0   # PLAN §6 y §10: sin datos válidos durante 60 s → rojo y "desactualizado"


class FeedHealth:
    def __init__(self, clock: Callable[[], float] = time.monotonic) -> None:
        self._clock = clock
        self._started_at = clock()
        self._last_ok: float | None = None
        self._errored = False

    def mark_ok(self) -> None:
        """Llamar cuando se recibe un dato válido (incluso si el precio no cambió)."""
        self._last_ok = self._clock()
        self._errored = False

    def mark_error(self) -> None:
        """Llamar ante 429, 5xx, JSON inválido, respuesta vacía o excepción de red."""
        self._errored = True

    def seconds_since_ok(self) -> float:
        reference = self._last_ok if self._last_ok is not None else self._started_at
        return self._clock() - reference

    def is_stale(self) -> bool:
        return self.seconds_since_ok() > STALE_AFTER_SECONDS

    def status(self) -> LinkStatus:
        if self.is_stale():
            return LinkStatus.DISCONNECTED
        if self._errored or self._last_ok is None:
            return LinkStatus.RECONNECTING
        return LinkStatus.CONNECTED
```

Transiciones:

| Situación | Estado |
|---|---|
| Dato válido reciente, sin error | `connected` (verde) |
| Error (429/5xx/JSON/vacío) con dato reciente | `reconnecting` (amarillo) |
| Arranque sin ningún dato todavía | `reconnecting` |
| Sin dato válido durante más de 60 s | `disconnected` (rojo), `is_stale() == True` |

### 3.4 Parámetros de la aplicación (`runtime.py`)

Un único objeto que `main.py` guarda en `app.state` y que las rutas usan:

```python
# backend/app/market_data/runtime.py
from dataclasses import dataclass

from .base import MarketDataProvider
from .health import FeedHealth
from .hub import MarketDataHub
from .types import LinkStatus


@dataclass(slots=True)
class MarketData:
    hub: MarketDataHub
    health: FeedHealth
    provider: MarketDataProvider

    def status(self) -> LinkStatus:
        return self.health.status()

    def quote(self, ticker: str) -> dict | None:
        """Datos para la watchlist y la tabla de posiciones."""
        state = self.hub.get(ticker)
        if state is None:
            return None
        reference = self.hub.reference(ticker)
        change_pct = None
        if reference:
            change_pct = round((state.price - reference) / reference * 100, 2)
        return {
            "ticker": ticker,
            "price": state.price,
            "previous_price": state.previous_price,
            "reference_price": reference,
            "change_pct": change_pct,
            "timestamp": state.timestamp,
            "stale": self.health.is_stale(),
        }
```

---

## 4. Proveedores: interfaz común y plantilla de bucle

### 4.1 Base abstracta (`base.py`)

La versión actual repite el bucle, el estado de tickers y el `start`/`stop` en cada implementación. Aquí la base aporta la plantilla; cada proveedor implementa solo `poll()` y la validación. El bucle captura cualquier excepción (R9): un error no detiene el sondeo.

```python
# backend/app/market_data/base.py
import asyncio
import logging
from abc import ABC, abstractmethod

from .health import FeedHealth
from .hub import MarketDataHub

logger = logging.getLogger(__name__)


class MarketDataProvider(ABC):
    interval_seconds: float

    def __init__(self, hub: MarketDataHub, health: FeedHealth) -> None:
        self.hub = hub
        self.health = health
        self._tickers: set[str] = set()
        self._task: asyncio.Task | None = None

    # ---- conjunto vigilado -------------------------------------------------

    @property
    def tickers(self) -> frozenset[str]:
        return frozenset(self._tickers)

    def add_ticker(self, ticker: str) -> None:
        self._tickers.add(ticker)

    def remove_ticker(self, ticker: str) -> None:
        self._tickers.discard(ticker)

    # ---- ciclo de vida -----------------------------------------------------

    async def start(self) -> None:
        self._task = asyncio.create_task(self._loop(), name=f"{type(self).__name__}-poller")

    async def stop(self) -> None:
        if self._task is None:
            return
        self._task.cancel()
        try:
            await self._task
        except asyncio.CancelledError:
            pass
        self._task = None
        await self.close()

    async def _loop(self) -> None:
        while True:
            try:
                await self.poll()
            except asyncio.CancelledError:
                raise
            except Exception:  # R9: ningún fallo mata el bucle
                logger.exception("Fallo inesperado en el proveedor de datos de mercado")
                self.health.mark_error()
            await asyncio.sleep(self.interval_seconds)

    async def close(self) -> None:
        """Recursos adicionales al detener (p. ej. cliente HTTP). Por defecto, nada."""

    # ---- contrato que implementa cada fuente -------------------------------

    @abstractmethod
    async def poll(self) -> None:
        """Una vuelta de producción: obtener precios y llamar a `hub.ingest()`.

        Debe llamar a `health.mark_ok()` ante datos válidos y a `health.mark_error()`
        ante fallos esperados. Público en las implementaciones para poder testearlo
        sin temporizadores.
        """

    @abstractmethod
    async def validate_ticker(self, ticker: str) -> None:
        """Lanza UnknownTickerError si la fuente no conoce el ticker, o
        ProviderUnavailableError si no puede comprobarlo. Retorna si es válido."""
```

### 4.2 Errores (`errors.py`) y validación de formato (`validation.py`)

```python
# backend/app/market_data/errors.py
class UnknownTickerError(Exception):
    """El ticker no existe en la fuente. La API lo traduce a 404."""

    def __init__(self, ticker: str) -> None:
        super().__init__(f"Ticker no encontrado: {ticker}")
        self.ticker = ticker


class ProviderUnavailableError(Exception):
    """No se pudo validar por cuota (429), error de red o 5xx. La API lo traduce a 503."""
```

```python
# backend/app/market_data/validation.py
import re

TICKER_PATTERN = re.compile(r"[A-Z]{1,5}(\.[A-Z])?")


class InvalidTickerError(ValueError):
    """Formato incorrecto. La API lo traduce a 422."""


def normalize_ticker(raw: str) -> str:
    """`aapl` -> `AAPL`; `BRK.B` válido; `AAPL1` o `""` no válidos."""
    ticker = raw.strip().upper()
    if not TICKER_PATTERN.fullmatch(ticker):
        raise InvalidTickerError(raw)
    return ticker
```

### 4.3 Validador con caché (`TickerValidator`)

PLAN §8: el resultado de validar un ticker se cachea por ticker, existente o no. Los errores de cuota o red **no** se cachean: un 429 no debe marcar un ticker como inexistente. Un lock por ticker evita dos llamadas simultáneas para el mismo símbolo.

```python
# backend/app/market_data/validator.py
import asyncio
from typing import Awaitable, Callable

from .errors import UnknownTickerError


class TickerValidator:
    def __init__(self, remote_exists: Callable[[str], Awaitable[bool]]) -> None:
        self._remote_exists = remote_exists          # lanza ProviderUnavailableError si falla
        self._known: dict[str, bool] = {}            # True = existe, False = no existe
        self._locks: dict[str, asyncio.Lock] = {}

    async def ensure_valid(self, ticker: str) -> None:
        cached = self._known.get(ticker)
        if cached is None:
            lock = self._locks.setdefault(ticker, asyncio.Lock())
            async with lock:
                cached = self._known.get(ticker)
                if cached is None:
                    cached = await self._remote_exists(ticker)   # no cachea si lanza
                    self._known[ticker] = cached
        if not cached:
            raise UnknownTickerError(ticker)
```

---

## 5. Simulador GBM (`simulator.py`)

### 5.1 Calibración del tiempo

La versión actual usa `EFFECTIVE_DT_PER_TICK = 1/360`, que equivale a **un año simulado por cada 3 minutos reales**. Con σ = 0.28, AAPL se mueve ≈1.5 % por tick y ≈16 % por minuto: en una hora la mediana cae a ≈640 USD y TSLA a ≈33 USD (ver `review_changes_codex.md`, hallazgo 5). No es "dramático pero no absurdo".

Propuesta: **un día de mercado simulado por cada 3 minutos reales**, es decir `dt = (1/252) / 360`. Con eso AAPL se mueve ≈0.09 % por tick y ≈1 % por minuto.

```python
# backend/app/market_data/simulator_config.py
from dataclasses import dataclass


@dataclass(frozen=True, slots=True)
class TickerConfig:
    seed_price: float
    drift: float          # μ anualizado. 0.10 = 10 %/año
    volatility: float     # σ anualizado. 0.28 = 28 %/año
    sector: str


DEFAULT_TICKERS: dict[str, TickerConfig] = {
    "AAPL":  TickerConfig(190.00, 0.10, 0.28, "tech"),
    "GOOGL": TickerConfig(175.00, 0.09, 0.30, "tech"),
    "MSFT":  TickerConfig(420.00, 0.10, 0.26, "tech"),
    "AMZN":  TickerConfig(185.00, 0.11, 0.32, "tech"),
    "TSLA":  TickerConfig(250.00, 0.05, 0.55, "auto"),
    "NVDA":  TickerConfig(135.00, 0.18, 0.50, "tech"),
    "META":  TickerConfig(580.00, 0.10, 0.34, "tech"),
    "JPM":   TickerConfig(215.00, 0.07, 0.22, "finance"),
    "V":     TickerConfig(310.00, 0.08, 0.20, "finance"),
    "NFLX":  TickerConfig(700.00, 0.09, 0.33, "media"),
}

# Tickers fuera del catálogo: precio semilla aleatorio y parámetros genéricos (PLAN §6)
GENERIC_SEED_PRICE_RANGE = (50.0, 300.0)
GENERIC_TICKER_DRIFT = 0.06
GENERIC_TICKER_VOLATILITY = 0.30
GENERIC_TICKER_SECTOR = "general"

# Correlación (modelo de tres factores: mercado + sector + idiosincrático)
MARKET_CORRELATION = 0.35
SECTOR_CORRELATION = 0.55

# Eventos idiosincráticos (saltos del 2-5 %)
# 1/2400 por ticker y tick = un salto por ticker cada ~20 min reales a 2 ticks/s.
EVENT_PROBABILITY_PER_TICK = 1 / 2400
EVENT_MAGNITUDE_RANGE = (0.02, 0.05)

# Reloj de mercado
TICK_INTERVAL_SECONDS = 0.5
TRADING_DAYS_PER_YEAR = 252
SIMULATED_DAY_REAL_SECONDS = 180                                    # 1 día simulado = 3 min reales
TICKS_PER_SIMULATED_DAY = SIMULATED_DAY_REAL_SECONDS / TICK_INTERVAL_SECONDS   # 360
DT_PER_TICK = (1 / TRADING_DAYS_PER_YEAR) / TICKS_PER_SIMULATED_DAY            # ≈ 1.10e-5 años

MIN_PRICE = 0.01
```

> **Decisión pendiente:** ritmo de simulación (§10, punto 2). Esta propuesta es la recomendada; se valida visualmente y con el test de calibración de §9.

### 5.2 Correlación (`correlation.py`)

```python
# backend/app/market_data/correlation.py
import random

from .simulator_config import MARKET_CORRELATION, SECTOR_CORRELATION


def correlated_shocks(rng: random.Random, sectors_by_ticker: dict[str, str]) -> dict[str, float]:
    """Un Z ~ N(0, 1) por ticker, con correlación de mercado y de sector.

    Recibe el sector por ticker (no lee la configuración) para admitir tickers genéricos.
    Los pesos se normalizan para que cada Z tenga varianza 1.
    """
    z_market = rng.gauss(0.0, 1.0)
    sectors = set(sectors_by_ticker.values())
    z_sector = {s: rng.gauss(0.0, 1.0) for s in sectors}

    w_market = MARKET_CORRELATION
    w_sector = SECTOR_CORRELATION * (1 - MARKET_CORRELATION)
    w_idio = 1 - w_market - w_sector
    norm = (w_market**2 + w_sector**2 + w_idio**2) ** 0.5

    shocks: dict[str, float] = {}
    for ticker, sector in sectors_by_ticker.items():
        z_idio = rng.gauss(0.0, 1.0)
        shocks[ticker] = (w_market * z_market + w_sector * z_sector[sector] + w_idio * z_idio) / norm
    return shocks
```

### 5.3 Proveedor simulado (`simulator.py`)

```python
# backend/app/market_data/simulator.py
import math
import random
import time

from .base import MarketDataProvider
from .correlation import correlated_shocks
from .health import FeedHealth
from .hub import MarketDataHub
from .simulator_config import (
    DEFAULT_TICKERS,
    DT_PER_TICK,
    EVENT_MAGNITUDE_RANGE,
    EVENT_PROBABILITY_PER_TICK,
    GENERIC_SEED_PRICE_RANGE,
    GENERIC_TICKER_DRIFT,
    GENERIC_TICKER_SECTOR,
    GENERIC_TICKER_VOLATILITY,
    MIN_PRICE,
    TICK_INTERVAL_SECONDS,
    TickerConfig,
)


class MarketSimulator(MarketDataProvider):
    interval_seconds = TICK_INTERVAL_SECONDS

    def __init__(self, hub: MarketDataHub, health: FeedHealth, *, seed: int | None = None) -> None:
        super().__init__(hub, health)
        self._rng = random.Random(seed)
        self._cfg: dict[str, TickerConfig] = {}
        self._price: dict[str, float] = {}      # precio interno sin redondear

    # ---- conjunto vigilado: el simulador solo genera precios de lo que pide la app

    def add_ticker(self, ticker: str) -> None:
        if ticker not in self._cfg:
            cfg = self._make_config(ticker)
            self._cfg[ticker] = cfg
            self._price[ticker] = cfg.seed_price
        # La referencia se fija siempre: `hub.drop()` la borra al quitar el ticker.
        self.hub.set_reference(ticker, self._cfg[ticker].seed_price)   # precio de arranque
        super().add_ticker(ticker)

    def _make_config(self, ticker: str) -> TickerConfig:
        if ticker in DEFAULT_TICKERS:
            return DEFAULT_TICKERS[ticker]
        low, high = GENERIC_SEED_PRICE_RANGE
        return TickerConfig(
            seed_price=self._rng.uniform(low, high),
            drift=GENERIC_TICKER_DRIFT,
            volatility=GENERIC_TICKER_VOLATILITY,
            sector=GENERIC_TICKER_SECTOR,
        )

    # ---- producción ---------------------------------------------------------

    async def poll(self) -> None:
        await self.step()

    async def step(self) -> None:
        """Un paso de simulación para todos los tickers vigilados. Público para tests deterministas."""
        now = time.time()
        if not self._tickers:
            self.health.mark_ok()
            return

        sectors = {t: self._cfg[t].sector for t in self._tickers}
        shocks = correlated_shocks(self._rng, sectors)

        for ticker in sorted(self._tickers):
            cfg = self._cfg[ticker]
            prev = self._price[ticker]
            drift = (cfg.drift - 0.5 * cfg.volatility**2) * DT_PER_TICK
            diffusion = cfg.volatility * math.sqrt(DT_PER_TICK) * shocks[ticker]
            new_price = prev * math.exp(drift + diffusion)

            if self._rng.random() < EVENT_PROBABILITY_PER_TICK:
                magnitude = self._rng.uniform(*EVENT_MAGNITUDE_RANGE)
                new_price *= 1 + self._rng.choice((-1, 1)) * magnitude

            new_price = max(new_price, MIN_PRICE)
            self._price[ticker] = new_price
            self.hub.ingest(ticker, new_price, now)

        self.health.mark_ok()

    async def validate_ticker(self, ticker: str) -> None:
        """El simulador acepta cualquier ticker con formato válido (PLAN §8). Sin llamadas externas."""
        return None
```

Notas:
- La matemática usa `dt` ya calibrado; `DT_PER_TICK` es la única constante de tiempo.
- `hub.ingest` redondea a 4 decimales; el simulador conserva el precio sin redondear para no acumular error de redondeo.
- La referencia del simulador es el precio semilla, que coincide con el precio de arranque del proceso (PLAN §6).

---

## 6. Cliente de Massive (`massive_client.py`)

### 6.1 Configuración (`settings.py`) — una sola fuente de verdad

La versión actual lee el entorno en tres sitios (`massive_config.py`, `factory.py` y el valor por defecto de `__init__`), y `MASSIVE_BASE_URL` no está en `PLAN.md` §5. Aquí hay una única lectura y la URL es constante.

```python
# backend/app/market_data/settings.py
import os
from dataclasses import dataclass

MASSIVE_BASE_URL = "https://api.massive.com"   # constante; no se configura por entorno
MIN_POLL_INTERVAL_SECONDS = 2.0


@dataclass(frozen=True, slots=True)
class MarketDataSettings:
    massive_api_key: str
    poll_interval_seconds: float

    @classmethod
    def from_env(cls) -> "MarketDataSettings":
        interval = float(os.environ.get("MASSIVE_POLL_INTERVAL_SECONDS", "15"))
        return cls(
            massive_api_key=os.environ.get("MASSIVE_API_KEY", "").strip(),
            poll_interval_seconds=max(interval, MIN_POLL_INTERVAL_SECONDS),
        )

    @property
    def use_massive(self) -> bool:
        return bool(self.massive_api_key)
```

### 6.2 Parseo del snapshot (sin fallbacks)

PLAN §6: `price = lastTrade.p`, `timestamp = lastTrade.t`. Si falta `lastTrade.p` no se emite nada: el precio anterior en caché se mantiene. Los fallbacks `day.c` / `prevDay.c` presentan un cierre antiguo como precio actual y producían destellos falsos; se eliminan (`review_changes_codex.md`, hallazgo 8). `prevDay.c` se usa **solo** como referencia del % de cambio, nunca como precio.

```python
# backend/app/market_data/massive_parse.py
from dataclasses import dataclass


@dataclass(frozen=True, slots=True)
class SnapshotPoint:
    ticker: str
    price: float
    observed_epoch: float          # lastTrade.t viene en milisegundos
    prev_close: float | None       # referencia para el % de cambio diario


def parse_snapshot(payload: dict) -> list[SnapshotPoint]:
    """Convierte la respuesta de `/v2/snapshot/.../tickers` en puntos válidos.

    Omite cualquier entrada sin `lastTrade.p` y `lastTrade.t`. No lanza excepciones
    por entradas individuales mal formadas.
    """
    if not isinstance(payload, dict):
        return []
    points: list[SnapshotPoint] = []
    for item in payload.get("tickers") or []:
        if not isinstance(item, dict):
            continue
        ticker = item.get("ticker")
        last = item.get("lastTrade") or {}
        price = last.get("p")
        observed_ms = last.get("t")
        if not ticker or price is None or observed_ms is None:
            continue
        prev_close = (item.get("prevDay") or {}).get("c")
        points.append(SnapshotPoint(
            ticker=ticker,
            price=float(price),
            observed_epoch=float(observed_ms) / 1000.0,
            prev_close=float(prev_close) if prev_close is not None else None,
        ))
    return points
```

### 6.3 Proveedor Massive (`massive_client.py`)

```python
# backend/app/market_data/massive_client.py
import logging

import httpx

from .base import MarketDataProvider
from .errors import ProviderUnavailableError
from .health import FeedHealth
from .hub import MarketDataHub
from .massive_parse import parse_snapshot
from .settings import MASSIVE_BASE_URL
from .validator import TickerValidator

logger = logging.getLogger(__name__)

SNAPSHOT_PATH = "/v2/snapshot/locale/us/markets/stocks/tickers"
REFERENCE_PATH = "/v3/reference/tickers/{ticker}"
REQUEST_TIMEOUT_SECONDS = 10.0


class MassiveMarketDataProvider(MarketDataProvider):
    def __init__(
        self,
        hub: MarketDataHub,
        health: FeedHealth,
        *,
        api_key: str,
        poll_interval_seconds: float = 15.0,
        client: httpx.AsyncClient | None = None,     # inyectable en tests (MockTransport)
    ) -> None:
        super().__init__(hub, health)
        self.interval_seconds = poll_interval_seconds
        self._client = client or httpx.AsyncClient(
            base_url=MASSIVE_BASE_URL,
            headers={"Authorization": f"Bearer {api_key}"},
            timeout=REQUEST_TIMEOUT_SECONDS,
        )
        self._validator = TickerValidator(self._remote_exists)

    async def close(self) -> None:
        await self._client.aclose()

    # ---- sondeo ------------------------------------------------------------

    async def poll(self) -> None:
        """Una llamada por lotes para toda la unión de tickers. Nunca lanza."""
        if not self._tickers:          # no llamar a la API con `tickers=""`
            return

        try:
            resp = await self._client.get(
                SNAPSHOT_PATH,
                params={"tickers": ",".join(sorted(self._tickers))},
            )
            if resp.status_code != 200:
                # 429 (cuota), 5xx, 401/403: se mantiene la última caché válida
                logger.warning("Massive snapshot devolvió HTTP %s", resp.status_code)
                self.health.mark_error()
                return
            payload = resp.json()
        except (httpx.HTTPError, ValueError) as exc:    # red, timeout, cuerpo no JSON
            logger.warning("Fallo al consultar Massive: %s", exc)
            self.health.mark_error()
            return

        points = parse_snapshot(payload)
        if not points:                  # respuesta vacía: tratarla como fallo (PLAN §6)
            self.health.mark_error()
            return

        self.health.mark_ok()
        for point in points:
            if point.prev_close is not None:
                self.hub.set_reference(point.ticker, point.prev_close)
            self.hub.ingest(point.ticker, point.price, point.observed_epoch)

    # ---- validación de altas y compras -----------------------------------

    async def validate_ticker(self, ticker: str) -> None:
        await self._validator.ensure_valid(ticker)

    async def _remote_exists(self, ticker: str) -> bool:
        """Una llamada a `/v3/reference/tickers/{ticker}`. Nunca se llama desde el bucle de sondeo."""
        try:
            resp = await self._client.get(REFERENCE_PATH.format(ticker=ticker))
        except httpx.HTTPError as exc:
            raise ProviderUnavailableError(str(exc)) from exc

        if resp.status_code == 200:
            return True
        if resp.status_code == 404:
            return False
        raise ProviderUnavailableError(f"Massive devolvió HTTP {resp.status_code}")
```

Puntos clave:
- `poll()` nunca lanza: todos los fallos esperados se convierten en `mark_error()` y la caché conserva el último valor (PLAN §6).
- Un ticker sin `lastTrade` en la respuesta simplemente no se actualiza.
- Un 429 en `validate_ticker` lanza `ProviderUnavailableError` y **no** se cachea; la API responde `503`.

---

## 7. Arranque y ciclo de vida (`factory.py`, `main.py`)

```python
# backend/app/market_data/factory.py
from .base import MarketDataProvider
from .health import FeedHealth
from .hub import MarketDataHub
from .massive_client import MassiveMarketDataProvider
from .settings import MarketDataSettings
from .simulator import MarketSimulator


def build_provider(
    hub: MarketDataHub,
    health: FeedHealth,
    settings: MarketDataSettings,
) -> MarketDataProvider:
    if settings.use_massive:
        return MassiveMarketDataProvider(
            hub,
            health,
            api_key=settings.massive_api_key,
            poll_interval_seconds=settings.poll_interval_seconds,
        )
    return MarketSimulator(hub, health)
```

```python
# backend/app/main.py (fragmento)
from contextlib import asynccontextmanager

from fastapi import FastAPI

from .db.init import ensure_db_initialized
from .db.queries import load_interest_tickers          # watchlist ∪ posiciones con quantity > 0
from .market_data.factory import build_provider
from .market_data.health import FeedHealth
from .market_data.hub import MarketDataHub
from .market_data.runtime import MarketData
from .market_data.settings import MarketDataSettings


@asynccontextmanager
async def lifespan(app: FastAPI):
    ensure_db_initialized()

    hub = MarketDataHub()
    health = FeedHealth()
    provider = build_provider(hub, health, MarketDataSettings.from_env())
    app.state.market = MarketData(hub=hub, health=health, provider=provider)

    for ticker in load_interest_tickers():
        provider.add_ticker(ticker)

    await provider.start()
    try:
        yield
    finally:
        await provider.stop()


app = FastAPI(lifespan=lifespan)
```

### Sincronizar el conjunto vigilado

El conjunto del proveedor es **la unión** watchlist ∪ posiciones abiertas. Esto se recalcula cuando cambia la watchlist o una posición. Un ticker sale del proveedor solo si ya no está en ninguno de los dos conjuntos.

```python
# backend/app/services/interest.py
def sync_interest(market, watchlist: set[str], positions: set[str]) -> None:
    """Deja el proveedor exactamente con watchlist ∪ posiciones, sin olvidar tickers en uso."""
    wanted = watchlist | positions
    current = set(market.provider.tickers)

    for ticker in wanted - current:
        market.provider.add_ticker(ticker)
    for ticker in current - wanted:
        market.provider.remove_ticker(ticker)
        market.hub.drop(ticker)
```

Llamadas desde las rutas:
- `POST /api/watchlist` → tras el `INSERT`, `sync_interest(...)`.
- `DELETE /api/watchlist/{ticker}` → tras el `DELETE`, `sync_interest(...)`. Si hay posición, el ticker se queda.
- Operación que deja una posición en 0 → `sync_interest(...)`.
- Cambios del LLM (`watchlist_changes` y `trades`) → mismo criterio, al final de la operación.

---

## 8. Uso desde la API

### 8.1 Ejecución de operaciones (precio y validación)

```python
# backend/app/services/pricing.py
from ..market_data.errors import ProviderUnavailableError, UnknownTickerError


class PriceUnavailable(Exception):
    """El ticker es válido pero aún no hay precio. La API responde 503."""


async def price_for_trade(market, ticker: str, side: str) -> float:
    """Precio de ejecución: último precio en caché.

    Validación de existencia solo para altas y compras (PLAN §8). Las ventas usan
    la posición existente y no llaman a Massive.
    """
    state = market.hub.get(ticker)
    if state is None and side == "buy":
        # ticker desconocido en caché: validar antes de usarlo
        await market.provider.validate_ticker(ticker)   # UnknownTickerError → 404; ProviderUnavailableError → 503
    if state is None:
        raise PriceUnavailable(ticker)
    return state.price
```

Traducción de errores (capa API):

| Excepción | HTTP | Cuerpo |
|---|---|---|
| `InvalidTickerError`, `side` no válido, cantidad fuera de rango | 422 | `{"detail": "..."}` |
| `UnknownTickerError` | 404 | `{"detail": "Ticker no encontrado: XXXX"}` |
| `ProviderUnavailableError`, `PriceUnavailable` | 503 | `{"detail": "..."}` |

> Nota: el orden de validación de `PLAN.md` §8 es formato (422) → existencia (404) → saldo o acciones (400). `price_for_trade` se llama después del formato y antes del saldo.

### 8.2 Watchlist y cartera

```python
# Fragmento de la ruta GET /api/watchlist
@router.get("/api/watchlist")
async def get_watchlist(request: Request, db=Depends(get_db)):
    market = request.app.state.market
    rows = db.execute("SELECT ticker FROM watchlist ORDER BY added_at").fetchall()
    items = []
    for (ticker,) in rows:
        quote = market.quote(ticker)
        items.append(quote or {"ticker": ticker, "price": None, "stale": True})
    return {"items": items, "status": market.status().value}
```

El campo `status` del envelope alimenta el indicador del encabezado en la carga inicial. Los cambios posteriores llegan por SSE (§9).

---

## 9. Endpoint SSE (`routes/stream.py`)

Cambios respecto a la versión actual:
- El filtro lo aplica el propio stream con `provider.tickers` (la unión), así que el frontend no recibe precios de tickers que no le interesan.
- El snapshot inicial solo incluye los tickers de la unión con precio conocido (PLAN §6: último precio aunque no haya cambiado).
- El latido incluye el estado de conexión, para que el indicador se actualice sin una petición aparte.
- Un cliente lento recibe el centinela `None` y su stream termina; el navegador reconecta solo.

```python
# backend/app/routes/stream.py
import asyncio
import json

from fastapi import APIRouter, Request
from sse_starlette.sse import EventSourceResponse

router = APIRouter()
HEARTBEAT_SECONDS = 10


@router.get("/api/stream/prices")
async def stream_prices(request: Request):
    market = request.app.state.market

    async def event_generator():
        # 1. Snapshot: último precio conocido de cada ticker de la unión
        for event in market.hub.snapshot(set(market.provider.tickers)):
            yield {"event": "price", "data": json.dumps(event)}

        # 2. Suscripción en vivo
        queue = market.hub.subscribe()
        try:
            while True:
                if await request.is_disconnected():
                    break
                try:
                    tick = await asyncio.wait_for(queue.get(), timeout=HEARTBEAT_SECONDS)
                except asyncio.TimeoutError:
                    yield {
                        "event": "ping",
                        "data": json.dumps({
                            "status": market.status().value,
                            "stale": market.health.is_stale(),
                        }),
                    }
                    continue

                if tick is None:          # cola desbordada: cerrar y dejar que el cliente reconecte
                    break
                if tick.ticker in market.provider.tickers:
                    yield {"event": "price", "data": json.dumps(tick.to_sse_dict())}
        finally:
            market.hub.unsubscribe(queue)

    return EventSourceResponse(event_generator())
```

Formato en el cable:

```
event: price
data: {"ticker":"AAPL","price":191.23,"previous_price":190.87,"timestamp":"2026-11-29T10:15:30.512+00:00","direction":"up"}

event: ping
data: {"status":"connected","stale":false}
```

> El evento `ping` es un añadido respecto a `PLAN.md` §6, que solo describe `price`. Hay que registrarlo en el plan antes de implementar el frontend.

---

## 10. Decisiones pendientes

| # | Tema | Propuesta | Alternativa | Afecta a |
|---|---|---|---|---|
| 1 | Nombre del campo previo | `previous_price` (PLAN §6, interfaz) | `prev_price` (código actual) | `types.py`, `test_types.py:32`, frontend |
| 2 | Ritmo de simulación | 1 día simulado = 3 min reales (§5.1) | 1 año = 3 min (código actual) | `simulator_config.py`, tests de calibración |
| 3 | Frecuencia de saltos | 1/2400 por ticker y tick (~1 cada 20 min por ticker) | 0.0008 (código actual, ~1 cada 10 min por ticker) | `simulator_config.py` |
| 4 | Dónde vive la caché de validación | En el proveedor Massive (§6.3), con `validate_ticker` en la interfaz | En la capa de servicio | `base.py`, `massive_client.py` |
| 5 | Presupuesto del plan gratuito | Sondeo de 15 s = 4 llamadas/min; 1 llamada/min libre para validaciones (cacheadas) | Sondeo de 20 s para más margen | `settings.py` |
| 6 | Snapshot por lotes y límites | Asumidos según `massive_api.md`; **verificar contra la documentación vigente antes de implementar** (PLAN §13) | — | `massive_client.py` |
| 7 | Filtro "solo si cambió" en simulador | Se aplica igual en ambas fuentes (en el hub). Con el simulador el efecto es mínimo | Solo en Massive | `hub.py` |
| 8 | Evento `ping` en SSE | Incluir `status` y `stale` (§9) | Solo heartbeat vacío y un endpoint aparte para el estado | `stream.py`, `PLAN.md` §6 |

---

## 11. Cambios respecto al código actual

| Archivo actual | Acción | Motivo (fuente) |
|---|---|---|
| `types.py`: `prev_price`, `timestamp` de emisión | Renombrar y usar hora de observación | R3, R4 (`review_changes_codex` 3-4) |
| `cache.py` (`PriceCache` con lock y `snapshot()`) | Sustituir por `hub.py` sin lock | `review.md` simplificaciones |
| `wiring.py` | Eliminar; la función pasa a `hub` | `review.md` simplificaciones |
| `base.py` (ABC sin plantilla) | Añadir plantilla de bucle y `validate_ticker` | `review.md` simplificaciones; R9 |
| `simulator.py`: `tick_once()` con `on_tick` | Sustituir por `step()` con `hub.ingest()` | interfaz común |
| `simulator_config.py`: `EFFECTIVE_DT_PER_TICK = 1/360`, prob. 0.0008 | Recalibrar | `review_changes_codex` 5-6 |
| `massive_client.py`: fallbacks `day.c` / `prevDay.c` como precio | Eliminar; `prevDay.c` solo como referencia | R8 |
| `massive_client.py`: `resp.json()` sin protección | Capturar `ValueError`; respuesta vacía = error | R1 |
| `massive_client.py`: `poll_once` con lista vacía | Retornar antes de llamar | R12 |
| `massive_client.py`: `validate_ticker` sin caché ni callers | `TickerValidator` con caché y `ensure_valid` | C1, C2, R11 |
| `massive_config.py`: `MASSIVE_BASE_URL` configurable | Constante en `settings.py` | R16 |
| `factory.py`: relee el entorno con `.strip()` | Un solo `MarketDataSettings.from_env()` | R17 |
| (no existe) | `health.py`, `runtime.py`, `settings.py`, `validation.py`, `errors.py` | R6, R7, R15 |
| (no existe) | `.env.example` con `MASSIVE_API_KEY`, `MASSIVE_POLL_INTERVAL_SECONDS`, `LLM_MOCK`, `OPENROUTER_API_KEY` | R15 |

Además, en `.gitignore`, `.end` debe corregirse a `.env` (R14).

---

## 12. Pruebas

Todas las pruebas usan reloj inyectable, `seed` fijo y `httpx.MockTransport`, sin `asyncio.sleep` reales. Se ejecutan con `cd backend && uv run pytest`.

### 12.1 Hub

```python
# backend/tests/market_data/test_hub.py
import asyncio
import pytest

from app.market_data.hub import MarketDataHub
from app.market_data.types import Direction


def test_first_observation_emits_flat_tick():
    hub = MarketDataHub()
    tick = hub.ingest("AAPL", 190.0, observed_epoch=1_700_000_000.0)
    assert tick is not None
    assert tick.direction == Direction.FLAT
    assert tick.previous_price == tick.price == 190.0


def test_unchanged_price_is_not_emitted_but_refreshes_timestamp():
    hub = MarketDataHub()
    hub.ingest("AAPL", 190.0, observed_epoch=1_700_000_000.0)
    assert hub.ingest("AAPL", 190.0, observed_epoch=1_700_000_015.0) is None
    assert hub.get("AAPL").timestamp.startswith("2023-11-14T22:13:35")  # 1_700_000_015 s


def test_direction_and_previous_price_on_change():
    hub = MarketDataHub()
    hub.ingest("AAPL", 190.0, 1.0)
    tick = hub.ingest("AAPL", 191.5, 2.0)
    assert tick.direction == Direction.UP
    assert tick.previous_price == 190.0
    tick = hub.ingest("AAPL", 189.0, 3.0)
    assert tick.direction == Direction.DOWN


@pytest.mark.parametrize("bad", [0.0, -1.0, float("nan"), float("inf")])
def test_invalid_prices_are_discarded(bad):
    hub = MarketDataHub()
    assert hub.ingest("AAPL", bad, 1.0) is None
    assert hub.get("AAPL") is None


def test_reference_can_be_set_before_first_price():
    hub = MarketDataHub()
    hub.set_reference("AAPL", 187.9)
    assert hub.reference("AAPL") == 187.9


@pytest.mark.asyncio
async def test_slow_subscriber_receives_sentinel_and_is_removed():
    hub = MarketDataHub()
    q = hub.subscribe()
    for i in range(300):                   # más que SUBSCRIBER_QUEUE_SIZE
        hub.ingest("AAPL", 100.0 + i, float(i))
    items = []
    while not q.empty():
        items.append(q.get_nowait())
    assert items[-1] is None
    hub.ingest("AAPL", 999.0, 999.0)
    assert q.empty()                       # ya no recibe nada


@pytest.mark.asyncio
async def test_all_subscribers_receive_the_same_tick():
    hub = MarketDataHub()
    a, b = hub.subscribe(), hub.subscribe()
    hub.ingest("MSFT", 420.0, 1.0)
    assert (await a.get()).ticker == "MSFT"
    assert (await b.get()).ticker == "MSFT"
```

### 12.2 Salud de la conexión

```python
# backend/tests/market_data/test_health.py
from app.market_data.health import FeedHealth
from app.market_data.types import LinkStatus


class FakeClock:
    def __init__(self) -> None:
        self.now = 0.0

    def __call__(self) -> float:
        return self.now


def test_status_transitions():
    clock = FakeClock()
    health = FeedHealth(clock=clock)
    assert health.status() == LinkStatus.RECONNECTING        # arranque sin datos

    health.mark_ok()
    assert health.status() == LinkStatus.CONNECTED

    health.mark_error()
    assert health.status() == LinkStatus.RECONNECTING        # amarillo

    health.mark_ok()
    assert health.status() == LinkStatus.CONNECTED

    clock.now += 61
    assert health.is_stale()
    assert health.status() == LinkStatus.DISCONNECTED        # rojo
```

### 12.3 Parseo y proveedor Massive

```python
# backend/tests/market_data/test_massive_client.py
import httpx
import asyncio

import asyncio

import httpx
import pytest

from app.market_data.errors import ProviderUnavailableError, UnknownTickerError
from app.market_data.health import FeedHealth
from app.market_data.hub import MarketDataHub
from app.market_data.massive_client import MassiveMarketDataProvider
from app.market_data.massive_parse import parse_snapshot

SNAPSHOT = {
    "status": "OK",
    "tickers": [{
        "ticker": "AAPL",
        "lastTrade": {"p": 189.72, "t": 1_735_000_000_000},
        "prevDay": {"c": 187.9},
        "day": {"c": 189.0},
    }],
}


def make_provider(handler, tickers=("AAPL",)):
    hub, health = MarketDataHub(), FeedHealth()
    client = httpx.AsyncClient(
        base_url="https://api.massive.com",
        transport=httpx.MockTransport(handler),
    )
    provider = MassiveMarketDataProvider(hub, health, api_key="test", client=client)
    for t in tickers:
        provider.add_ticker(t)
    return provider, hub, health


def test_parse_uses_last_trade_and_ignores_day_close_fallback():
    points = parse_snapshot({"tickers": [{"ticker": "AAPL", "day": {"c": 189.0}}]})
    assert points == []                       # sin lastTrade.p no hay precio


def test_parse_handles_non_dict_payload():
    assert parse_snapshot(None) == []
    assert parse_snapshot([]) == []


@pytest.mark.asyncio
async def test_poll_sets_reference_and_observed_timestamp():
    provider, hub, health = make_provider(lambda req: httpx.Response(200, json=SNAPSHOT))
    await provider.poll()
    assert hub.get("AAPL").price == 189.72
    assert hub.get("AAPL").timestamp.startswith("2024-12-24")   # 1_735_000_000 s
    assert hub.reference("AAPL") == 187.9
    assert health.status().value == "connected"


@pytest.mark.asyncio
async def test_poll_does_not_call_api_without_tickers():
    calls = []
    provider, _, _ = make_provider(lambda req: calls.append(req) or httpx.Response(200, json={}), tickers=())
    await provider.poll()
    assert calls == []


@pytest.mark.asyncio
@pytest.mark.parametrize("response", [
    httpx.Response(200, content=b""),                 # cuerpo vacío (R1)
    httpx.Response(200, content=b"<html>"),           # no JSON
    httpx.Response(200, json={"tickers": []}),        # sin datos
    httpx.Response(429, json={"status": "ERROR"}),    # cuota
    httpx.Response(503),
])
async def test_failed_poll_keeps_cache_and_marks_error(response):
    first = httpx.Response(200, json=SNAPSHOT)
    responses = iter([first, response])
    provider, hub, health = make_provider(lambda req: next(responses))

    await provider.poll()                  # dato válido
    await provider.poll()                  # fallo
    assert hub.get("AAPL").price == 189.72 # la caché no se borra
    assert health.status().value == "reconnecting"


@pytest.mark.asyncio
async def test_loop_survives_unexpected_exception():
    provider, _, health = make_provider(lambda req: httpx.Response(200, json=SNAPSHOT))

    async def boom():
        raise RuntimeError("bug inesperado")

    provider.poll = boom
    provider.interval_seconds = 0.01
    await provider.start()
    await asyncio.sleep(0.05)
    assert provider._task is not None and not provider._task.done()   # sigue vivo
    await provider.stop()


@pytest.mark.asyncio
async def test_validation_caches_positive_and_negative_results():
    calls = []

    def handler(req):
        calls.append(req.url.path)
        if req.url.path.endswith("/ZZZZ"):
            return httpx.Response(404)
        return httpx.Response(200, json={"results": {}})

    provider, _, _ = make_provider(handler, tickers=())
    await provider.validate_ticker("AAPL")
    await provider.validate_ticker("AAPL")
    with pytest.raises(UnknownTickerError):
        await provider.validate_ticker("ZZZZ")
    with pytest.raises(UnknownTickerError):
        await provider.validate_ticker("ZZZZ")
    assert len(calls) == 2                 # una llamada por ticker


@pytest.mark.asyncio
async def test_validation_does_not_cache_rate_limit_errors():
    responses = iter([httpx.Response(429), httpx.Response(200, json={})])
    provider, _, _ = make_provider(lambda req: next(responses), tickers=())
    with pytest.raises(ProviderUnavailableError):
        await provider.validate_ticker("AAPL")
    await provider.validate_ticker("AAPL")  # la segunda vez sí se consulta
```

### 12.4 Simulador

```python
# backend/tests/market_data/test_simulator.py
import math
import statistics

import pytest

from app.market_data.health import FeedHealth
from app.market_data.hub import MarketDataHub
from app.market_data.simulator import MarketSimulator
from app.market_data.simulator_config import DT_PER_TICK, EVENT_PROBABILITY_PER_TICK


@pytest.mark.asyncio
async def test_seed_determinism():
    async def run(seed):
        hub = MarketDataHub()
        sim = MarketSimulator(hub, FeedHealth(), seed=seed)
        sim.add_ticker("AAPL")
        for _ in range(50):
            await sim.step()
        return hub.get("AAPL").price
    assert await run(7) == await run(7)


@pytest.mark.asyncio
async def test_reference_is_seed_price_and_generic_tickers_get_range_price():
    hub = MarketDataHub()
    sim = MarketSimulator(hub, FeedHealth(), seed=1)
    sim.add_ticker("AAPL")
    sim.add_ticker("PYPL")
    assert hub.reference("AAPL") == 190.0
    assert 50.0 <= hub.reference("PYPL") <= 300.0


@pytest.mark.asyncio
async def test_calibration_one_simulated_day_per_three_minutes():
    """Por tick, AAPL (σ=0.28) debe moverse ≈ σ·√dt ≈ 0.093 %. Umbrales holgados."""
    hub = MarketDataHub()
    sim = MarketSimulator(hub, FeedHealth(), seed=42)
    sim.add_ticker("AAPL")
    log_returns = []
    last = None
    for _ in range(3000):
        await sim.step()
        price = hub.get("AAPL").price
        if last is not None:
            log_returns.append(math.log(price / last))
        last = price
    per_tick_std = statistics.pstdev(log_returns)
    expected = 0.28 * math.sqrt(DT_PER_TICK)
    assert 0.6 * expected < per_tick_std < 1.4 * expected


@pytest.mark.asyncio
async def test_no_tick_emitted_for_empty_watchlist_but_health_ok():
    health = FeedHealth()
    sim = MarketSimulator(MarketDataHub(), health, seed=1)
    await sim.step()
    assert health.status().value == "connected"


def test_jump_probability_constant_documented():
    assert math.isclose(EVENT_PROBABILITY_PER_TICK, 1 / 2400)
```

### 12.5 Validación de formato

```python
# backend/tests/market_data/test_validation.py
import pytest

from app.market_data.validation import InvalidTickerError, normalize_ticker


@pytest.mark.parametrize("raw,expected", [("aapl", "AAPL"), (" msft ", "MSFT"), ("BRK.B", "BRK.B")])
def test_accepts_and_normalizes(raw, expected):
    assert normalize_ticker(raw) == expected


@pytest.mark.parametrize("raw", ["", "AAPL1", "TOOLONGX", "BRK.BB", "A-B", "AAPL.", "."])
def test_rejects_invalid_format(raw):
    with pytest.raises(InvalidTickerError):
        normalize_ticker(raw)
```

### 12.6 Pruebas de integración recomendadas (no unitarias)

- `GET /api/stream/prices`: snapshot inicial solo con tickers de la unión; un tick de un ticker fuera de la unión no llega al cliente; `ping` incluye `status`.
- Watchlist: añadir y quitar un ticker llama a `sync_interest`; quitar un ticker con posición lo deja en el proveedor.
- Compra de un ticker no conocido con Massive: 404 si no existe, 503 con 429, 200 si existe.
- E2E con `LLM_MOCK=true`: el simulador arranca con seed fijo para trayectorias reproducibles.

---

## 13. Dependencias (`backend/pyproject.toml`)

```toml
[project]
dependencies = [
    "fastapi",
    "uvicorn[standard]",
    "sse-starlette",
    "httpx",
    "pydantic",
    # ...litellm y el resto del backend
]

[dependency-groups]
dev = [
    "pytest",
    "pytest-asyncio",
]

[tool.pytest.ini_options]
asyncio_mode = "auto"    # opcional: evita repetir @pytest.mark.asyncio
```

`numpy` no se necesita: el simulador usa `random` de la biblioteca estándar, como en la implementación actual.

---

## 14. Resumen de la especificación

- Un hub, una tarea de fondo, un `FeedHealth`: todo lo demás lee de ahí.
- El proveedor produce observaciones; el hub decide qué es un cambio, calcula la dirección y difunde.
- Ningún fallo de red, JSON o cuota detiene el bucle ni borra la caché; sí cambia el estado de conexión.
- Los precios nunca vienen de un cierre antiguo: solo de `lastTrade`. El cierre sirve de referencia para el % diario.
- Las validaciones de altas y compras se cachean por ticker; los errores de cuota no se cachean.
- Toda la configuración de Massive sale de una única función, `MarketDataSettings.from_env()`.
