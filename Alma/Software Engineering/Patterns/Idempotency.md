# Idempotency 🔁

> Operaciones seguras de repetir.

---

## Concepto

```
┌─────────────────────────────────────────────────────────────────┐
│                      Idempotency                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Idempotent:           No Idempotent:                           │
│  ────────────          ──────────────                           │
│  GET /users/1          POST /orders (creates new)               │
│  PUT /users/1 {data}   POST /increment (adds each time)        │
│  DELETE /users/1                                                │
│                                                                  │
│  f(f(x)) = f(x)   →   Same result if repeated                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Idempotency Key

```python
from fastapi import Header
import redis


cache = redis.Redis()


@app.post("/orders")
async def create_order(
    order: OrderCreate,
    idempotency_key: str = Header(...)
):
    # Check if already processed
    cached = cache.get(f"idempotency:{idempotency_key}")
    if cached:
        return json.loads(cached)
    
    # Process
    result = await process_order(order)
    
    # Cache with TTL
    cache.setex(
        f"idempotency:{idempotency_key}",
        86400,  # 24 hours
        json.dumps(result)
    )
    
    return result
```

---

## Database

```python
async def create_payment(idempotency_key: str, data: dict):
    try:
        payment = await db.payments.insert().values(
            idempotency_key=idempotency_key,
            **data
        )
        return payment
    except IntegrityError:
        # Already exists, return existing
        return await db.payments.get(idempotency_key=idempotency_key)
```

---

## Client Side

```python
import uuid


def make_request(data: dict):
    key = str(uuid.uuid4())
    
    for attempt in range(3):
        response = requests.post(
            "/orders",
            json=data,
            headers={"Idempotency-Key": key}
        )
        
        if response.ok:
            return response.json()
```

---

## Conceptos Relacionados

- [[Retry Pattern]] - Retries
- [[Distributed Systems Basics]] - Distributed
- [[API Design]] - API patterns
- [[Software Engineering]] - Índice

---

*"Safe to retry, always."*
