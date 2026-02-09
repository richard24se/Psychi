# Generators and Iterators 🔄

> Lazy evaluation para memoria eficiente.

---

## Iterator Protocol

```python
# iterator.py
"""Custom iterator siguiendo el protocolo."""

class CountUp:
    """Iterator que cuenta desde start hasta end."""
    
    def __init__(self, start: int, end: int):
        self.current = start
        self.end = end
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.current > self.end:
            raise StopIteration
        
        value = self.current
        self.current += 1
        return value


# Uso
for num in CountUp(1, 5):
    print(num)  # 1, 2, 3, 4, 5
```

---

## Generators

```python
# generators.py
"""Generators para memory-efficient processing."""
from typing import Generator, Iterator
import logging

logger = logging.getLogger(__name__)


def count_up(start: int, end: int) -> Generator[int, None, None]:
    """Generator simple."""
    current = start
    while current <= end:
        yield current
        current += 1


# Uso
for num in count_up(1, 5):
    print(num)


# Generator expression (one-liner)
squares = (x ** 2 for x in range(1000000))  # No consume memoria


def read_large_file(path: str) -> Generator[str, None, None]:
    """Lee archivo línea por línea sin cargarlo entero."""
    with open(path, "r") as f:
        for line in f:
            yield line.strip()


def batch_processor(items: Iterator, batch_size: int = 100) -> Generator[list, None, None]:
    """Procesa items en batches."""
    batch = []
    for item in items:
        batch.append(item)
        if len(batch) >= batch_size:
            yield batch
            batch = []
    if batch:  # Último batch
        yield batch


# Uso
for batch in batch_processor(range(1000), batch_size=100):
    process_batch(batch)
```

---

## Generator con send()

```python
# coroutine_generator.py
"""Generator como coroutine (pre-asyncio)."""

def accumulator() -> Generator[int, int, None]:
    """Generator que recibe valores con send()."""
    total = 0
    while True:
        value = yield total
        if value is not None:
            total += value


acc = accumulator()
next(acc)       # Iniciar generator
acc.send(10)    # Returns 10
acc.send(20)    # Returns 30
acc.send(5)     # Returns 35
```

---

## yield from

```python
# yield_from.py
"""Delegación a sub-generators."""

def flatten(nested: list) -> Generator:
    """Aplana lista anidada."""
    for item in nested:
        if isinstance(item, list):
            yield from flatten(item)  # Delega al sub-generator
        else:
            yield item


nested = [1, [2, 3, [4, 5]], 6, [7]]
list(flatten(nested))  # [1, 2, 3, 4, 5, 6, 7]
```

---

## Memory Comparison

```python
# memory_comparison.py
"""Comparación de memoria."""
import sys

# Lista: todo en memoria
list_data = [x ** 2 for x in range(1000000)]
print(f"List: {sys.getsizeof(list_data):,} bytes")  # ~8.6 MB

# Generator: lazy
gen_data = (x ** 2 for x in range(1000000))
print(f"Generator: {sys.getsizeof(gen_data):,} bytes")  # ~112 bytes!
```

---

## Async Generators

```python
# async_generator.py
"""Async generators para I/O."""
from typing import AsyncGenerator


async def fetch_pages(url: str) -> AsyncGenerator[dict, None]:
    """Fetch páginas lazy."""
    page = 1
    while True:
        data = await fetch(f"{url}?page={page}")
        if not data["items"]:
            break
        yield data
        page += 1


async for page in fetch_pages("https://api.example.com/items"):
    process(page)
```

---

## Conceptos Relacionados

- [[High-Performance Python]] - Optimización
- [[AsyncIO Deep Dive]] - Async generators
- [[Memory Management]] - Gestión de memoria
- [[Software Engineering]] - Índice principal

---

*"Generate values on-demand, not all at once."*
