# Memory Profiling with Memray 🧠

> Profiling de memoria con Memray: el profiler más potente para Python.

---

## Instalación

```bash
pip install memray
```

---

## Uso Básico

```bash
# Ejecutar con memray
memray run mi_script.py

# Generar reporte HTML
memray flamegraph output.bin -o flamegraph.html

# Tabla de allocations
memray table output.bin

# Stats rápidas
memray stats output.bin

# Tree view
memray tree output.bin
```

---

## Programático

```python
import memray

# Context manager
with memray.Tracker("output.bin"):
    data = process_large_dataset()

# Con opciones
with memray.Tracker(
    "output.bin",
    native_traces=True,       # Incluir C extensions
    follow_fork=True,         # Seguir procesos hijo
    memory_interval_ms=10,    # Muestreo cada 10ms
):
    resultado = heavy_computation()
```

---

## Detectar Memory Leaks

```python
import memray

# Tracking de live allocations
with memray.Tracker("leak_check.bin", trace_python_allocators=True):
    leaky_function()

# Generar reporte de leaks
# memray flamegraph --leaks leak_check.bin
```

---

## Ejemplo Práctico: Encontrar el Problema

```python
def process_files_bad():
    """❌ Usa mucha memoria - carga todo."""
    all_data = []
    for filename in get_files():
        with open(filename) as f:
            all_data.append(f.read())  # Acumula en RAM
    return analyze(all_data)


def process_files_good():
    """✅ Usa generators - memoria constante."""
    def file_reader():
        for filename in get_files():
            with open(filename) as f:
                yield f.read()
    return analyze_streaming(file_reader())
```

---

## Métricas Clave

| Métrica | Qué Buscar |
|---------|------------|
| **Peak Memory** | Máximo uso de RAM |
| **Total Allocations** | Cantidad de allocs |
| **Leaked Memory** | Memoria no liberada |
| **Allocation Rate** | Allocs/segundo |

---

## tracemalloc (stdlib)

```python
import tracemalloc

tracemalloc.start()

# Tu código
data = load_and_process()

snapshot = tracemalloc.take_snapshot()
stats = snapshot.statistics('lineno')

print("Top 10 memory users:")
for stat in stats[:10]:
    print(stat)
```

---

## Conceptos Relacionados

- [[Python Profiling with cProfile]] - CPU profiling
- [[Py-Spy Live Profiler]] - Live profiling
- [[Lazy Evaluation Patterns]] - Reducir memoria
- [[Generator Pipelines]] - Procesamiento streaming
- [[Python GC Tuning]] - Garbage collector

---

*"Memory leaks in Python are real. Memray finds them."*
