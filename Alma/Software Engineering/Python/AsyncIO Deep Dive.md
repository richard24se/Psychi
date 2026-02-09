# AsyncIO Deep Dive 🔄

> Concurrencia non-blocking para alto rendimiento en Python.

---

## Contenido

1. [Conceptos Básicos](#conceptos-básicos)
2. [Coroutines y Tasks](#coroutines-y-tasks)
3. [Concurrencia](#concurrencia)
4. [Patrones Avanzados](#patrones-avanzados)
5. [Best Practices](#best-practices)

---

## Conceptos Básicos

### Event Loop

```python
# basics.py
"""Fundamentos de asyncio."""
import asyncio
import logging

logger = logging.getLogger(__name__)


async def hello():
    """Coroutine básica."""
    logger.info("Hello")
    await asyncio.sleep(1)  # Non-blocking sleep
    logger.info("World")
    return "Done"


# Ejecutar
result = asyncio.run(hello())
print(result)  # "Done"
```

### Async vs Sync

```python
# comparison.py
"""Comparación sync vs async."""
import asyncio
import time


# Síncrono - bloquea
def sync_fetch(url: str) -> str:
    time.sleep(1)  # Bloquea el thread
    return f"Data from {url}"


def sync_main():
    start = time.time()
    results = [sync_fetch(f"url{i}") for i in range(5)]
    print(f"Sync: {time.time() - start:.2f}s")  # ~5 segundos


# Asíncrono - no bloquea
async def async_fetch(url: str) -> str:
    await asyncio.sleep(1)  # No bloquea
    return f"Data from {url}"


async def async_main():
    start = time.time()
    tasks = [async_fetch(f"url{i}") for i in range(5)]
    results = await asyncio.gather(*tasks)
    print(f"Async: {time.time() - start:.2f}s")  # ~1 segundo


sync_main()           # 5 segundos
asyncio.run(async_main())  # 1 segundo
```

---

## Coroutines y Tasks

```python
# tasks.py
"""Coroutines y Tasks."""
import asyncio
import logging

logger = logging.getLogger(__name__)


async def fetch_data(name: str, delay: float) -> dict:
    """Simula fetch de datos."""
    logger.info(f"Starting {name}")
    await asyncio.sleep(delay)
    logger.info(f"Finished {name}")
    return {"name": name, "data": f"Result from {name}"}


async def main():
    # Crear tasks (comienzan inmediatamente)
    task1 = asyncio.create_task(fetch_data("API1", 2))
    task2 = asyncio.create_task(fetch_data("API2", 1))
    task3 = asyncio.create_task(fetch_data("API3", 3))
    
    # Esperar todas
    results = await asyncio.gather(task1, task2, task3)
    
    return results


# Con timeout
async def with_timeout():
    try:
        result = await asyncio.wait_for(
            fetch_data("SlowAPI", 10),
            timeout=2.0
        )
    except asyncio.TimeoutError:
        logger.error("Timeout!")
        result = None
    return result


# Cancelar task
async def with_cancellation():
    task = asyncio.create_task(fetch_data("LongTask", 100))
    
    await asyncio.sleep(1)
    task.cancel()
    
    try:
        await task
    except asyncio.CancelledError:
        logger.info("Task was cancelled")
```

---

## Concurrencia

### gather vs wait

```python
# concurrency.py
"""Patrones de concurrencia."""
import asyncio


async def process(n: int) -> int:
    await asyncio.sleep(0.1)
    if n == 3:
        raise ValueError("Error on 3")
    return n * 10


async def using_gather():
    """gather: espera todas, falla si una falla."""
    try:
        # return_exceptions=True para no fallar
        results = await asyncio.gather(
            process(1), process(2), process(3),
            return_exceptions=True
        )
        # results = [10, 20, ValueError("Error on 3")]
    except Exception as e:
        print(f"Error: {e}")


async def using_wait():
    """wait: más control sobre completadas/pendientes."""
    tasks = [asyncio.create_task(process(i)) for i in range(5)]
    
    done, pending = await asyncio.wait(
        tasks,
        return_when=asyncio.FIRST_COMPLETED
    )
    
    # Procesar completadas
    for task in done:
        if task.exception():
            print(f"Error: {task.exception()}")
        else:
            print(f"Result: {task.result()}")
    
    # Cancelar pendientes si es necesario
    for task in pending:
        task.cancel()


async def using_as_completed():
    """as_completed: procesa resultados conforme llegan."""
    tasks = [process(i) for i in range(5)]
    
    for coro in asyncio.as_completed(tasks):
        try:
            result = await coro
            print(f"Got: {result}")
        except Exception as e:
            print(f"Error: {e}")
```

### Semáforo para Rate Limiting

```python
# rate_limiting.py
"""Control de concurrencia con semáforos."""
import asyncio
import logging

logger = logging.getLogger(__name__)


class RateLimiter:
    """Limita requests concurrentes."""
    
    def __init__(self, max_concurrent: int = 10):
        self.semaphore = asyncio.Semaphore(max_concurrent)
    
    async def execute(self, coro):
        async with self.semaphore:
            return await coro


async def api_call(url: str, limiter: RateLimiter) -> dict:
    """API call con rate limiting."""
    async with limiter.semaphore:
        logger.info(f"Calling {url}")
        await asyncio.sleep(0.5)
        return {"url": url, "status": "ok"}


async def main():
    limiter = RateLimiter(max_concurrent=5)  # Máximo 5 concurrentes
    
    urls = [f"https://api.example.com/{i}" for i in range(20)]
    
    tasks = [api_call(url, limiter) for url in urls]
    results = await asyncio.gather(*tasks)
    
    return results
```

---

## Patrones Avanzados

### Producer-Consumer con Queue

```python
# producer_consumer.py
"""Patrón Producer-Consumer."""
import asyncio
import logging
from typing import Any

logger = logging.getLogger(__name__)


async def producer(queue: asyncio.Queue, n: int):
    """Produce items para la cola."""
    for i in range(n):
        item = f"item-{i}"
        await queue.put(item)
        logger.info(f"Produced: {item}")
        await asyncio.sleep(0.1)
    
    # Señal de fin
    await queue.put(None)


async def consumer(queue: asyncio.Queue, name: str):
    """Consume items de la cola."""
    while True:
        item = await queue.get()
        
        if item is None:
            await queue.put(None)  # Propagar fin
            break
        
        logger.info(f"Consumer {name}: processing {item}")
        await asyncio.sleep(0.2)
        queue.task_done()


async def main():
    queue = asyncio.Queue(maxsize=10)
    
    # Iniciar producer y consumers
    await asyncio.gather(
        producer(queue, 20),
        consumer(queue, "A"),
        consumer(queue, "B"),
        consumer(queue, "C")
    )
```

### Context Managers Async

```python
# context_managers.py
"""Context managers asíncronos."""
import asyncio
from contextlib import asynccontextmanager


class AsyncDatabaseConnection:
    """Conexión async a BD."""
    
    async def __aenter__(self):
        await self.connect()
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.disconnect()
    
    async def connect(self):
        await asyncio.sleep(0.1)
        print("Connected")
    
    async def disconnect(self):
        await asyncio.sleep(0.1)
        print("Disconnected")


@asynccontextmanager
async def get_connection():
    """Context manager funcional."""
    conn = await create_connection()
    try:
        yield conn
    finally:
        await conn.close()


# Uso
async def main():
    async with AsyncDatabaseConnection() as db:
        # Usar conexión
        pass
```

---

## Best Practices

| Practice | Description |
|----------|-------------|
| **Nunca bloquear** | Usar `await` siempre, nunca `time.sleep()` |
| **Limitar concurrencia** | Usar Semaphore para evitar sobrecarga |
| **Manejar excepciones** | `return_exceptions=True` en gather |
| **Cancelar limpiamente** | Manejar `CancelledError` |
| **Evitar GIL** | Para CPU-bound usar `ProcessPoolExecutor` |

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - Framework async
- [[Redis Caching]] - Redis async
- [[Python GIL]] - Global Interpreter Lock
- [[Threading vs Multiprocessing]] - Otras opciones
- [[Software Engineering]] - Índice principal

---

*"Concurrency is not parallelism, but it enables parallelism."*
