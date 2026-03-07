# Python Profiling with cProfile 📊

> Profiling de CPU para encontrar cuellos de botella en Python.

---

## cProfile Básico

```python
import cProfile
import pstats

# Profiling de función
cProfile.run('mi_funcion()', 'output.prof')

# Leer resultados
stats = pstats.Stats('output.prof')
stats.sort_stats('cumulative')
stats.print_stats(20)
```

---

## Decorador de Profiling

```python
import cProfile
import functools
import pstats
from io import StringIO


def profile(func):
    """Decorador para profiling de funciones."""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        profiler = cProfile.Profile()
        profiler.enable()
        result = func(*args, **kwargs)
        profiler.disable()
        
        stream = StringIO()
        stats = pstats.Stats(profiler, stream=stream)
        stats.sort_stats('cumulative')
        stats.print_stats(15)
        print(stream.getvalue())
        
        return result
    return wrapper


@profile
def process_data(data):
    """Función a analizar."""
    # ... código costoso
    pass
```

---

## Context Manager

```python
import cProfile
import pstats
from contextlib import contextmanager


@contextmanager
def profiling(sort_by='cumulative', limit=20):
    """Context manager para profiling."""
    profiler = cProfile.Profile()
    profiler.enable()
    try:
        yield profiler
    finally:
        profiler.disable()
        stats = pstats.Stats(profiler)
        stats.sort_stats(sort_by)
        stats.print_stats(limit)


# Uso
with profiling(sort_by='tottime', limit=10):
    resultado = calcular_algo_pesado()
```

---

## Interpretar Resultados

| Columna | Significado |
|---------|-------------|
| `ncalls` | Número de llamadas |
| `tottime` | Tiempo total (sin subfunciones) |
| `percall` | tottime / ncalls |
| `cumtime` | Tiempo acumulado (con subfunciones) |
| `filename:lineno(function)` | Ubicación |

---

## Visualización con snakeviz

```bash
pip install snakeviz
python -m cProfile -o output.prof mi_script.py
snakeviz output.prof  # Abre browser con gráfico interactivo
```

---

## line_profiler (Por Línea)

```python
# pip install line_profiler

@profile  # Decorador especial de line_profiler
def heavy_function():
    data = load_data()        # Line 1: 0.5s
    processed = transform(data)  # Line 2: 3.2s  ← CUELLO DE BOTELLA
    result = aggregate(processed)  # Line 3: 0.1s
    return result
```

```bash
kernprof -l -v mi_script.py
```

---

## py-spy (Sin Instrumentación)

```bash
pip install py-spy

# Profiling sin modificar código
py-spy top --pid 12345
py-spy record -o profile.svg --pid 12345

# Profiling de script
py-spy record -o profile.svg -- python mi_script.py
```

---

## Conceptos Relacionados

- [[Memory Profiling with Memray]] - Memoria
- [[Py-Spy Live Profiler]] - Profiling live
- [[Benchmarking with pytest-benchmark]] - Benchmarks
- [[Go vs Python Performance]] - Comparación

---

*"Profile before you optimize. Always."*
