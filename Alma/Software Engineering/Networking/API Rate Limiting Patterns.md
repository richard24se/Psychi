# API Rate Limiting Patterns ⏱️

> Patrones de rate limiting para proteger APIs.

---

## Algoritmos

| Algoritmo | Descripción |
|-----------|-------------|
| **Token Bucket** | Tokens refill a fixed rate |
| **Sliding Window** | Count requests in window |
| **Fixed Window** | Count per time period |
| **Leaky Bucket** | Process at fixed rate |

---

## Redis Implementation

```python
import redis
import time

r = redis.Redis()

def rate_limit(key: str, limit: int, window: int) -> bool:
    """Sliding window rate limiter."""
    now = time.time()
    pipe = r.pipeline()
    pipe.zremrangebyscore(key, 0, now - window)
    pipe.zadd(key, {str(now): now})
    pipe.zcard(key)
    pipe.expire(key, window)
    results = pipe.execute()
    
    return results[2] <= limit

# Usage
if not rate_limit(f"rate:{user_id}", limit=100, window=60):
    raise HTTPException(429, "Rate limit exceeded")
```

---

## Response Headers

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 42
X-RateLimit-Reset: 1706745660
Retry-After: 30
```

---

## Conceptos Relacionados

- [[API Security]] - API Security
- [[Redis Data Structures]] - Redis
- [[Nginx Configuration]] - Nginx rate limiting

---

*"Rate limiting: protect your APIs from abuse."*
