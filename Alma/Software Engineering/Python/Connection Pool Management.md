# Connection Pool Management 🔌

> Gestión eficiente de pools de conexiones para DB, HTTP y Redis.

---

## ¿Por Qué Connection Pools?

```
Sin pool:  Request → Open conn → Query → Close conn  (100ms overhead)
Con pool:  Request → Get conn → Query → Return conn  (1ms overhead)
```

| Métrica | Sin Pool | Con Pool |
|---------|----------|----------|
| Latencia | +100ms/req | +1ms/req |
| Max connections | N requests | Pool size |
| Connection storms | ✅ Posible | ❌ Controlado |

---

## asyncpg Pool (PostgreSQL)

```python
import asyncpg

async def create_pool():
    pool = await asyncpg.create_pool(
        dsn="postgresql://user:pass@localhost/db",
        min_size=10,      # Conexiones mínimas activas
        max_size=50,      # Máximo de conexiones
        max_inactive_connection_lifetime=300,  # Tiempo idle antes de cerrar
        command_timeout=60,
    )
    return pool

# Usar
async def get_user(pool, user_id):
    async with pool.acquire() as conn:
        return await conn.fetchrow("SELECT * FROM users WHERE id=$1", user_id)
```

---

## SQLAlchemy Async Pool

```python
from sqlalchemy.ext.asyncio import create_async_engine

engine = create_async_engine(
    "postgresql+asyncpg://user:pass@localhost/db",
    pool_size=20,
    max_overflow=10,       # 10 conexiones extra temporales
    pool_timeout=30,       # Espera máxima para obtener conexión
    pool_recycle=1800,     # Reciclar conexiones cada 30 min
    pool_pre_ping=True,    # Verificar conexión antes de usar
)
```

---

## httpx Pool (HTTP)

```python
import httpx

# Reusar client = reusar connections
client = httpx.AsyncClient(
    timeout=30,
    limits=httpx.Limits(
        max_connections=100,
        max_keepalive_connections=20,
        keepalive_expiry=30,
    ),
)

async def fetch(url):
    return await client.get(url)

# Cerrar al final
await client.aclose()
```

---

## Redis Pool

```python
import redis.asyncio as aioredis

pool = aioredis.ConnectionPool.from_url(
    "redis://localhost",
    max_connections=50,
    decode_responses=True,
)
client = aioredis.Redis(connection_pool=pool)
```

---

## Sizing del Pool

| Factor | Fórmula |
|--------|---------|
| **DB Pool** | `connections = (cores * 2) + spindles` |
| **HTTP Pool** | `max_connections = expected_concurrent_reqs * 1.5` |
| **Redis Pool** | `max_connections = workers * avg_concurrent_ops` |

> [!TIP]
> Para PostgreSQL: pool_size = número de CPU cores × 2 + 1 es un buen punto de partida.

---

## Conceptos Relacionados

- [[Non-Blocking IO Architecture]] - Async I/O
- [[Uvloop and Event Loop Optimization]] - Event loop
- [[Python Profiling with cProfile]] - Profiling

---

*"A well-tuned pool is the difference between 1K and 10K req/s."*
