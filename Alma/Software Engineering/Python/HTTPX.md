# HTTPX 🌐

> Cliente HTTP async moderno para Python.

---

## Instalación

```bash
pip install httpx
```

---

## Sync

```python
import httpx


response = httpx.get('https://api.example.com/users')
print(response.status_code)
print(response.json())

# POST
response = httpx.post(
    'https://api.example.com/users',
    json={'name': 'John', 'email': 'john@e.com'}
)
```

---

## Async

```python
import httpx


async def fetch_data():
    async with httpx.AsyncClient() as client:
        response = await client.get('https://api.example.com/users')
        return response.json()


# Multiple concurrent requests
async def fetch_all():
    async with httpx.AsyncClient() as client:
        tasks = [
            client.get(f'https://api.example.com/users/{i}')
            for i in range(10)
        ]
        responses = await asyncio.gather(*tasks)
        return [r.json() for r in responses]
```

---

## Client Configuration

```python
client = httpx.AsyncClient(
    base_url='https://api.example.com',
    headers={'Authorization': 'Bearer token'},
    timeout=30.0,
    limits=httpx.Limits(max_connections=100)
)

async with client:
    response = await client.get('/users')
```

---

## Error Handling

```python
try:
    response = await client.get('/data')
    response.raise_for_status()
except httpx.HTTPStatusError as e:
    print(f"HTTP error: {e.response.status_code}")
except httpx.RequestError as e:
    print(f"Request error: {e}")
```

---

## Conceptos Relacionados

- [[AsyncIO Deep Dive]] - Async
- [[Requests]] - Sync alternative
- [[Retry Pattern]] - Retries
- [[Software Engineering]] - Índice

---

*"Async HTTP done right."*
