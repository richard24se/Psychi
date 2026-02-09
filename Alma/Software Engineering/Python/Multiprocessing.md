# Multiprocessing 🔀

> Paralelismo real para CPU-bound tasks.

---

## Process Pool

```python
from multiprocessing import Pool, cpu_count
import logging

logger = logging.getLogger(__name__)


def heavy_computation(n: int) -> int:
    """CPU-intensive task."""
    return sum(i * i for i in range(n))


if __name__ == "__main__":
    numbers = [1000000, 2000000, 3000000, 4000000]
    
    with Pool(processes=cpu_count()) as pool:
        results = pool.map(heavy_computation, numbers)
    
    print(results)
```

---

## ProcessPoolExecutor

```python
from concurrent.futures import ProcessPoolExecutor, as_completed


def process_item(item):
    return item ** 2


with ProcessPoolExecutor(max_workers=4) as executor:
    futures = {executor.submit(process_item, i): i for i in range(10)}
    
    for future in as_completed(futures):
        item = futures[future]
        result = future.result()
        print(f"{item} -> {result}")
```

---

## Shared State

```python
from multiprocessing import Process, Value, Array, Manager


# Value y Array para tipos simples
counter = Value('i', 0)
arr = Array('d', [0.0, 1.0, 2.0])


# Manager para estructuras complejas
with Manager() as manager:
    shared_dict = manager.dict()
    shared_list = manager.list()
```

---

## Conceptos Relacionados

- [[Threading]] - I/O-bound tasks
- [[AsyncIO Deep Dive]] - Concurrencia async
- [[High-Performance Python]] - Optimización
- [[Software Engineering]] - Índice

---

*"Bypass the GIL with processes."*
