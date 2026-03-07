# Uvloop and Event Loop Optimization ⚡

> Maximizar rendimiento del event loop de asyncio con uvloop.

---

## ¿Qué es uvloop?

uvloop es un event loop para asyncio basado en libuv (misma base que Node.js), 2-4x más rápido que el default.

```bash
pip install uvloop
```

---

## Activar uvloop

```python
# Opción 1: Global
import uvloop
uvloop.install()

# Opción 2: Explícito
import asyncio
import uvloop

async def main():
    # Tu app async
    pass

asyncio.set_event_loop_policy(uvloop.EventLoopPolicy())
asyncio.run(main())
```

---

## Con FastAPI/Uvicorn

```bash
# Uvicorn ya usa uvloop por defecto
uvicorn app:app --loop uvloop --workers 4

# En código
import uvicorn

if __name__ == "__main__":
    uvicorn.run(
        "app:app",
        host="0.0.0.0",
        port=8000,
        loop="uvloop",
        workers=4,
    )
```

---

## Benchmarks

| Operación | asyncio default | uvloop | Mejora |
|-----------|----------------|--------|--------|
| TCP echo | 30K req/s | 100K+ req/s | 3.3x |
| HTTP requests | 5K req/s | 15K req/s | 3x |
| DNS resolve | 8K/s | 20K/s | 2.5x |
| sleep(0) scheduling | 500K/s | 2M/s | 4x |

---

## Optimizaciones del Event Loop

```python
import asyncio


# 1. Usar gather para concurrencia
async def fetch_all(urls):
    """Ejecutar requests en paralelo."""
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_one(session, url) for url in urls]
        return await asyncio.gather(*tasks, return_exceptions=True)


# 2. Semaphore para limitar concurrencia
async def fetch_limited(urls, max_concurrent=50):
    """Limitar conexiones simultáneas."""
    sem = asyncio.Semaphore(max_concurrent)
    
    async def fetch_with_sem(url):
        async with sem:
            return await fetch_one(url)
    
    return await asyncio.gather(*[fetch_with_sem(u) for u in urls])


# 3. TaskGroup (Python 3.11+)
async def process_batch(items):
    """TaskGroup con error handling."""
    results = []
    async with asyncio.TaskGroup() as tg:
        for item in items:
            tg.create_task(process_item(item))
    return results


# 4. Queue para producer/consumer
async def producer_consumer():
    queue = asyncio.Queue(maxsize=100)
    
    async def producer():
        for i in range(1000):
            await queue.put(i)
        await queue.put(None)  # Señal de fin
    
    async def consumer():
        while True:
            item = await queue.get()
            if item is None:
                break
            await process(item)
            queue.task_done()
    
    await asyncio.gather(producer(), consumer())
```

---

## Anti-Patterns

| ❌ Error | ✅ Correcto |
|----------|-------------|
| `time.sleep()` en async | `await asyncio.sleep()` |
| `requests.get()` | `aiohttp` o `httpx` async |
| CPU-bound en event loop | `run_in_executor()` |
| `asyncio.wait()` sin timeout | Siempre usar `timeout=` |

---

## Conceptos Relacionados

- [[Non-Blocking IO Architecture]] - Arquitectura non-blocking
- [[Python Profiling with cProfile]] - Profiling
- [[Connection Pool Management]] - Pools async
- [[Go vs Python Performance]] - Comparación

---

*"uvloop makes Python's async as fast as Go and Node.js."*
