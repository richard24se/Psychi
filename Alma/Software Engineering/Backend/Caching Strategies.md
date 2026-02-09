# Caching Strategies 🗄️

> Patrones de caché para alto rendimiento.

---

## Patrones

```
┌─────────────────────────────────────────────────────────────────┐
│                    Caching Patterns                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Cache-Aside      │  Write-Through   │  Write-Behind            │
│  ────────────     │  ─────────────   │  ────────────            │
│  App → Cache?     │  App → Cache     │  App → Cache             │
│  Hit: return      │      → DB        │      (async → DB)        │
│  Miss: DB → Cache │  (sync both)     │                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Cache-Aside

```python
import redis
import json


cache = redis.Redis()


async def get_user(user_id: str) -> dict:
    # Check cache
    cached = cache.get(f"user:{user_id}")
    if cached:
        return json.loads(cached)
    
    # Miss: fetch from DB
    user = await db.get_user(user_id)
    
    # Store in cache
    cache.setex(
        f"user:{user_id}",
        3600,  # TTL 1 hour
        json.dumps(user)
    )
    
    return user
```

---

## Decorator Pattern

```python
from functools import wraps


def cached(ttl: int = 3600):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            key = f"{func.__name__}:{args}:{kwargs}"
            
            cached = cache.get(key)
            if cached:
                return json.loads(cached)
            
            result = await func(*args, **kwargs)
            cache.setex(key, ttl, json.dumps(result))
            return result
        
        return wrapper
    return decorator


@cached(ttl=300)
async def get_expensive_data(id: str):
    return await slow_query(id)
```

---

## Invalidation

```python
async def update_user(user_id: str, data: dict):
    await db.update_user(user_id, data)
    
    # Invalidate cache
    cache.delete(f"user:{user_id}")
    cache.delete(f"user_list")  # Related caches
```

---

## Conceptos Relacionados

- [[Redis Caching]] - Redis
- [[Performance Optimization]] - Performance
- [[Rate Limiting]] - Throttling
- [[Software Engineering]] - Índice

---

*"Cache what's hot, invalidate what changed."*
