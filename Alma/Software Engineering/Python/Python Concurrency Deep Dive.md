# Python Concurrency Deep Dive 🔄

> Threading, multiprocessing, y asyncio en Python.

---

## GIL y Elección

| Técnica | GIL | Mejor Para |
|---------|-----|-----------|
| Threading | ✅ Afectado | I/O bound (HTTP, DB) |
| Multiprocessing | ❌ No afectado | CPU bound (Math, ML) |
| Asyncio | ✅ Afectado | I/O bound (muchas conn) |

---

## Threading

```python
from concurrent.futures import ThreadPoolExecutor
import requests

urls = ["https://api.example.com/1", "https://api.example.com/2"]

with ThreadPoolExecutor(max_workers=10) as executor:
    results = list(executor.map(requests.get, urls))
```

---

## Multiprocessing

```python
from concurrent.futures import ProcessPoolExecutor

def cpu_intensive(n):
    return sum(i * i for i in range(n))

with ProcessPoolExecutor() as executor:
    results = list(executor.map(cpu_intensive, [10**7, 10**7, 10**7]))
```

---

## Asyncio

```python
import asyncio
import aiohttp

async def fetch(session, url):
    async with session.get(url) as response:
        return await response.json()

async def main():
    async with aiohttp.ClientSession() as session:
        tasks = [fetch(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
```

---

## Conceptos Relacionados

- [[Python Asyncio]] - Asyncio deep dive
- [[Python GIL]] - GIL explained
- [[Go Goroutines]] - Go concurrency

---

*"Choose your concurrency model wisely."*
