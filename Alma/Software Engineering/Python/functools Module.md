# functools Module 🔧

> Funciones de orden superior.

---

## lru_cache

```python
from functools import lru_cache


@lru_cache(maxsize=128)
def fibonacci(n: int) -> int:
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)


fibonacci(100)  # Muy rápido con cache

# Cache info
fibonacci.cache_info()
# CacheInfo(hits=98, misses=101, maxsize=128, currsize=101)

# Limpiar cache
fibonacci.cache_clear()
```

---

## cache (Python 3.9+)

```python
from functools import cache


@cache  # Sin límite
def expensive_computation(x: int) -> int:
    return complex_calculation(x)
```

---

## partial

```python
from functools import partial


def multiply(x: int, y: int) -> int:
    return x * y


double = partial(multiply, y=2)
triple = partial(multiply, y=3)

double(5)  # 10
triple(5)  # 15
```

---

## wraps

```python
from functools import wraps


def my_decorator(func):
    @wraps(func)  # Preserva metadata
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper


@my_decorator
def greet(name: str):
    """Greet someone."""
    return f"Hello, {name}"


greet.__name__  # "greet" (no "wrapper")
greet.__doc__   # "Greet someone."
```

---

## reduce

```python
from functools import reduce


# Suma acumulativa
total = reduce(lambda acc, x: acc + x, [1, 2, 3, 4, 5])
# 15

# Con valor inicial
product = reduce(lambda acc, x: acc * x, [1, 2, 3, 4], 1)
```

---

## Conceptos Relacionados

- [[Decorators Advanced]] - Decorators
- [[Caching Strategies]] - Patterns
- [[High-Performance Python]] - Performance
- [[Software Engineering]] - Índice

---

*"Higher-order function utilities."*
