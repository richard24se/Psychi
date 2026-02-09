# Rate Limiting 🚦

> Proteger APIs de sobrecarga.

---

## Algoritmos

```
┌─────────────────────────────────────────────────────────────────┐
│                   Rate Limiting Algorithms                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Token Bucket      │  Sliding Window  │  Fixed Window           │
│  ────────────      │  ──────────────  │  ────────────           │
│  Tokens/second     │  Requests/min    │  Requests/period        │
│  Burst allowed     │  Smooth          │  Simple                 │
│  Refill rate       │  Moving average  │  Edge reset             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Redis Implementation

```python
import redis
import time


class RateLimiter:
    def __init__(self, redis_client: redis.Redis, limit: int, window: int):
        self.redis = redis_client
        self.limit = limit
        self.window = window
    
    def is_allowed(self, key: str) -> bool:
        """Sliding window rate limiter."""
        now = time.time()
        window_start = now - self.window
        
        pipe = self.redis.pipeline()
        
        # Remove old entries
        pipe.zremrangebyscore(key, 0, window_start)
        
        # Count current
        pipe.zcard(key)
        
        # Add new request
        pipe.zadd(key, {str(now): now})
        
        # Set expiry
        pipe.expire(key, self.window)
        
        results = pipe.execute()
        request_count = results[1]
        
        return request_count < self.limit


limiter = RateLimiter(redis_client, limit=100, window=60)

if not limiter.is_allowed(f"user:{user_id}"):
    raise HTTPException(429, "Rate limit exceeded")
```

---

## FastAPI slowapi

```python
from slowapi import Limiter
from slowapi.util import get_remote_address


limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter


@app.get("/api/data")
@limiter.limit("10/minute")
async def get_data(request: Request):
    return {"data": "value"}
```

---

## Conceptos Relacionados

- [[Redis Caching]] - Redis
- [[OWASP Top 10]] - Security
- [[DDoS Protection]] - Protection
- [[Software Engineering]] - Índice

---

*"Protect your API from abuse."*
