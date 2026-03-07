# Python Type Hints 📘

> Type hints avanzados en Python 3.12+.

---

## Basics

```python
def greet(name: str, times: int = 1) -> str:
    return f"Hello {name}! " * times

def process(items: list[str]) -> dict[str, int]:
    return {item: len(item) for item in items}
```

---

## Advanced

```python
from typing import TypeVar, Protocol, Callable

T = TypeVar('T')

def first(items: list[T]) -> T | None:
    return items[0] if items else None

# Protocol (structural typing)
class Printable(Protocol):
    def __str__(self) -> str: ...

def print_all(items: list[Printable]) -> None:
    for item in items:
        print(str(item))

# Callable
Handler = Callable[[str, int], bool]
```

---

## Python 3.12+ Syntax

```python
# Type alias
type Vector = list[float]
type Matrix = list[Vector]

# Generic function
def first[T](items: list[T]) -> T | None:
    return items[0] if items else None

# Generic class
class Stack[T]:
    def __init__(self) -> None:
        self._items: list[T] = []
    
    def push(self, item: T) -> None:
        self._items.append(item)
```

---

## Conceptos Relacionados

- [[Pydantic Models]] - Pydantic
- [[FastAPI Deep Dive]] - FastAPI
- [[TypeScript Best Practices]] - TypeScript types

---

*"Types: documentation that the compiler checks."*
