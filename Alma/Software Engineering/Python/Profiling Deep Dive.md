# Profiling Deep Dive 🔍

> Herramientas para analizar rendimiento y memoria en Python.

---

## cProfile

```python
# profiling.py
"""Profiling con cProfile."""
import cProfile
import pstats
from io import StringIO


def expensive_function():
    """Función a analizar."""
    result = []
    for i in range(10000):
        result.append(sum(range(i)))
    return result


# Profiling básico
cProfile.run("expensive_function()")


# Con análisis detallado
profiler = cProfile.Profile()
profiler.enable()

expensive_function()

profiler.disable()

# Formatear resultados
stream = StringIO()
stats = pstats.Stats(profiler, stream=stream)
stats.sort_stats("cumulative")
stats.print_stats(10)  # Top 10
print(stream.getvalue())
```

---

## line_profiler

```python
# Instalar: pip install line_profiler

# slow_code.py
@profile  # Decorador especial
def slow_function():
    total = 0
    for i in range(1000):          # Line 1
        total += sum(range(i))      # Line 2 (lenta)
        total += len(str(total))    # Line 3
    return total
```

```bash
kernprof -l -v slow_code.py
```

---

## memory_profiler

```python
# memory.py
from memory_profiler import profile


@profile
def memory_intensive():
    """Analiza uso de memoria línea por línea."""
    data = [i ** 2 for i in range(100000)]  # Lista grande
    filtered = [x for x in data if x % 2 == 0]
    del data  # Liberar memoria
    return sum(filtered)


memory_intensive()
```

---

## py-spy

```bash
# Profiling en vivo de proceso
pip install py-spy

# Flame graph
py-spy record -o profile.svg --pid 12345

# Top (estilo htop)
py-spy top --pid 12345
```

---

## memray

```python
# Tracking de memoria avanzado
# pip install memray

# Línea de comando
# memray run script.py
# memray flamegraph output.bin

# En código
import memray

with memray.Tracker("output.bin"):
    # Código a analizar
    data = [i for i in range(1000000)]
```

---

## tracemalloc

```python
# tracemalloc.py
"""Memory tracking incluido en stdlib."""
import tracemalloc


tracemalloc.start()

# Código a analizar
data = {i: str(i) * 100 for i in range(10000)}

# Snapshot
snapshot = tracemalloc.take_snapshot()
top_stats = snapshot.statistics("lineno")

print("Top 10 memory allocations:")
for stat in top_stats[:10]:
    print(stat)
```

---

## Patrones de Optimización

```python
# optimizations.py
"""Optimizaciones comunes."""

# ❌ Lista innecesaria
def bad():
    return sum([x ** 2 for x in range(1000000)])

# ✅ Generator expression
def good():
    return sum(x ** 2 for x in range(1000000))


# ❌ String concatenation
def bad_concat():
    result = ""
    for i in range(10000):
        result += str(i)
    return result

# ✅ Join
def good_concat():
    return "".join(str(i) for i in range(10000))


# ❌ Repeated lookups
def bad_lookup(data):
    for item in data:
        if item in data and len(data) > 0:
            pass

# ✅ Cache length
def good_lookup(data):
    data_set = set(data)
    for item in data:
        if item in data_set:
            pass
```

---

## Conceptos Relacionados

- [[High-Performance Python]] - Optimización general
- [[AsyncIO Deep Dive]] - Concurrencia
- [[Memory Management]] - Gestión de memoria
- [[Software Engineering]] - Índice principal

---

*"Measure first, optimize second."*
