# Python Profiling 📊

> Medir rendimiento de código Python.

---

## cProfile (CPU)

```python
import cProfile
import pstats


# Perfilar función
cProfile.run('my_function()')

# Guardar a archivo
cProfile.run('my_function()', 'output.prof')

# Analizar
stats = pstats.Stats('output.prof')
stats.sort_stats('cumulative')
stats.print_stats(10)
```

---

## Line Profiler

```bash
pip install line_profiler
```

```python
from line_profiler import profile


@profile
def slow_function():
    total = 0
    for i in range(1000000):
        total += i
    return total
```

```bash
kernprof -l -v script.py
```

---

## Memory Profiler

```bash
pip install memory_profiler
```

```python
from memory_profiler import profile


@profile
def memory_heavy():
    data = [i ** 2 for i in range(1000000)]
    return sum(data)
```

```bash
python -m memory_profiler script.py
```

---

## Timing (Simple)

```python
import time
from functools import wraps


def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__}: {elapsed:.4f}s")
        return result
    return wrapper


@timer
def my_function():
    pass
```

---

## Conceptos Relacionados

- [[High-Performance Python]] - Performance
- [[Caching Strategies]] - Optimization
- [[Threading vs Async]] - Concurrency
- [[Software Engineering]] - Índice

---

*"Measure before optimize."*
