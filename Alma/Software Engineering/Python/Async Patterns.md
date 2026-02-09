# Async Patterns Python 🔄

> Patrones para programación asíncrona.

---

## Gather vs TaskGroup

```python
import asyncio


# Gather - espera todos
async def fetch_all_gather():
    results = await asyncio.gather(
        fetch_user(1),
        fetch_user(2),
        fetch_user(3),
        return_exceptions=True
    )
    return results


# TaskGroup (Python 3.11+) - mejor manejo de errores
async def fetch_all_taskgroup():
    async with asyncio.TaskGroup() as tg:
        task1 = tg.create_task(fetch_user(1))
        task2 = tg.create_task(fetch_user(2))
    
    return [task1.result(), task2.result()]
```

---

## Semaphore

```python
# Limitar concurrencia
semaphore = asyncio.Semaphore(10)


async def limited_fetch(url: str):
    async with semaphore:
        return await fetch(url)


# Procesar 100 URLs con máximo 10 concurrentes
await asyncio.gather(*[limited_fetch(url) for url in urls])
```

---

## Queue

```python
async def producer(queue: asyncio.Queue):
    for i in range(100):
        await queue.put(f"item-{i}")


async def consumer(queue: asyncio.Queue):
    while True:
        item = await queue.get()
        await process(item)
        queue.task_done()


queue = asyncio.Queue(maxsize=10)

await asyncio.gather(
    producer(queue),
    consumer(queue),
    consumer(queue)  # Multiple consumers
)
```

---

## Timeout

```python
async def with_timeout():
    try:
        result = await asyncio.wait_for(
            slow_operation(),
            timeout=5.0
        )
    except asyncio.TimeoutError:
        print("Operation timed out")
```

---

## Conceptos Relacionados

- [[AsyncIO Deep Dive]] - Fundamentos
- [[Threading]] - Diferencias
- [[Multiprocessing]] - CPU-bound
- [[Software Engineering]] - Índice

---

*"Concurrency patterns for scale."*
