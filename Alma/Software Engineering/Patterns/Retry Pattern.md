# Retry Pattern 🔁

> Reintentar operaciones fallidas automáticamente.

---

## Tenacity

```bash
pip install tenacity
```

```python
from tenacity import (
    retry, stop_after_attempt, wait_exponential,
    retry_if_exception_type
)


@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=2, max=10),
    retry=retry_if_exception_type((ConnectionError, TimeoutError))
)
async def fetch_data(url: str) -> dict:
    async with httpx.AsyncClient() as client:
        response = await client.get(url)
        response.raise_for_status()
        return response.json()
```

---

## Manual Implementation

```python
import asyncio
from typing import TypeVar, Callable

T = TypeVar('T')


async def retry_with_backoff(
    func: Callable[..., T],
    max_attempts: int = 3,
    base_delay: float = 1.0,
    max_delay: float = 30.0,
    exceptions: tuple = (Exception,)
) -> T:
    for attempt in range(max_attempts):
        try:
            return await func()
        except exceptions as e:
            if attempt == max_attempts - 1:
                raise
            
            delay = min(base_delay * (2 ** attempt), max_delay)
            await asyncio.sleep(delay)
```

---

## Con Circuit Breaker

```python
@retry(stop=stop_after_attempt(3))
@circuit_breaker(failure_threshold=5)
async def call_external_api():
    return await api_client.request()
```

---

## Idempotency

```python
# Para operaciones que se reintentan
async def create_order(idempotency_key: str, data: dict):
    existing = await db.get_by_key(idempotency_key)
    if existing:
        return existing  # Evitar duplicados
    
    order = await db.create(data, idempotency_key=idempotency_key)
    return order
```

---

## Conceptos Relacionados

- [[Circuit Breaker Pattern]] - Resilience
- [[Error Handling Patterns]] - Errors
- [[HTTPX]] - HTTP client
- [[Software Engineering]] - Índice

---

*"If at first you don't succeed..."*
