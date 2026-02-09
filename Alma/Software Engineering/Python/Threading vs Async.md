# Threading vs Async ⚔️

> Cuándo usar threading, multiprocessing, o async.

---

## Comparación

```
┌─────────────────────────────────────────────────────────────────┐
│              Threading vs Multiprocessing vs Async               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Threading         │  Multiprocessing   │  Async                │
│  ─────────         │  ───────────────   │  ─────                │
│  Concurrent, not   │  True parallelism  │  Cooperative          │
│  parallel (GIL)    │  Separate processes│  Single thread        │
│                    │                    │                       │
│  I/O bound OK      │  CPU bound         │  I/O bound best       │
│  CPU bound: no     │  High memory       │  Low memory           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Cuándo Usar

```python
# I/O Bound (HTTP, DB, Files) → Async
async def fetch_all_urls(urls: list[str]):
    async with httpx.AsyncClient() as client:
        tasks = [client.get(url) for url in urls]
        return await asyncio.gather(*tasks)


# CPU Bound (Math, Processing) → Multiprocessing
def process_images(images: list):
    with ProcessPoolExecutor() as executor:
        return list(executor.map(resize_image, images))


# Mixed → Combine both
async def process_and_fetch():
    # Run CPU work in process pool
    loop = asyncio.get_event_loop()
    result = await loop.run_in_executor(
        ProcessPoolExecutor(),
        cpu_intensive_function
    )
    return result
```

---

## Decision Tree

| Task | Choice |
|------|--------|
| HTTP calls | Async |
| Database | Async |
| File I/O | Threading/Async |
| CPU math | Multiprocessing |
| Image/Video | Multiprocessing |

---

## Conceptos Relacionados

- [[Async Patterns]] - Async
- [[Multiprocessing]] - Multiprocessing
- [[High-Performance Python]] - Performance
- [[Software Engineering]] - Índice

---

*"Right tool for the right task."*
