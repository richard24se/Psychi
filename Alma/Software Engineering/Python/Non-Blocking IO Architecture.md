# Non-Blocking IO Architecture 🚀

> Arquitectura 100% non-blocking para máximo throughput con mínima infraestructura.

---

## Concepto

```
┌──────────────────────────────────────────────────────────┐
│              Non-Blocking Architecture                    │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  Blocking (Traditional):                                 │
│  Request → Thread → Wait DB → Wait API → Response       │
│  1000 req = 1000 threads = 1000 × 1MB stack = 1GB RAM   │
│                                                          │
│  Non-Blocking (Async):                                   │
│  Request → Coroutine → Yield I/O → Process next req     │
│  1000 req = 1 thread + event loop = ~50MB RAM            │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## FastAPI Non-Blocking Stack

```python
from fastapi import FastAPI
from contextlib import asynccontextmanager
import asyncpg
import httpx
import aioredis

app = FastAPI()

# Connection pools (non-blocking)
db_pool = None
redis = None
http_client = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global db_pool, redis, http_client
    db_pool = await asyncpg.create_pool("postgresql://...", min_size=10, max_size=50)
    redis = await aioredis.from_url("redis://localhost")
    http_client = httpx.AsyncClient(timeout=30, limits=httpx.Limits(max_connections=100))
    yield
    await db_pool.close()
    await redis.close()
    await http_client.aclose()

app = FastAPI(lifespan=lifespan)

@app.get("/users/{user_id}")
async def get_user(user_id: int):
    # Todo non-blocking
    cached = await redis.get(f"user:{user_id}")
    if cached:
        return json.loads(cached)
    
    async with db_pool.acquire() as conn:
        user = await conn.fetchrow("SELECT * FROM users WHERE id=$1", user_id)
    
    await redis.setex(f"user:{user_id}", 300, json.dumps(dict(user)))
    return dict(user)
```

---

## Parallel I/O

```python
import asyncio

async def get_dashboard(user_id: int):
    """Ejecutar 3 queries en paralelo."""
    user, orders, notifications = await asyncio.gather(
        get_user(user_id),
        get_orders(user_id),
        get_notifications(user_id),
    )
    return {
        "user": user,
        "orders": orders,
        "notifications": notifications,
    }
    # 3 queries × 50ms cada una = 50ms total (no 150ms)
```

---

## Métricas de Rendimiento

| Arquitectura | Req/s | RAM | Latencia |
|-------------|-------|-----|----------|
| Sync (gunicorn) | 1-2K | 500MB | 100ms |
| Async (uvicorn) | 10-15K | 100MB | 20ms |
| Async + uvloop | 15-24K | 80MB | 10ms |

---

## Anti-Patterns

| ❌ Blocking | ✅ Non-Blocking |
|------------|-----------------|
| `requests.get()` | `httpx.AsyncClient` |
| `psycopg2` | `asyncpg` |
| `redis-py` sync | `aioredis` |
| `time.sleep()` | `asyncio.sleep()` |
| `open().read()` | `aiofiles.open()` |

---

## Conceptos Relacionados

- [[Uvloop and Event Loop Optimization]] - Event loop
- [[Connection Pool Management]] - Connection pools
- [[Go vs Python Performance]] - Comparación

---

*"10K+ req/s with minimal infrastructure. That's non-blocking."*
