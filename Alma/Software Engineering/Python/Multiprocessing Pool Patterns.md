# Multiprocessing Pool Patterns 🔄

> Bypass del GIL para CPU-bound con multiprocessing.

---

## Pool Básico

```python
from multiprocessing import Pool, cpu_count

def heavy_computation(n):
    """CPU-bound task."""
    return sum(i * i for i in range(n))

if __name__ == "__main__":
    with Pool(processes=cpu_count()) as pool:
        results = pool.map(heavy_computation, range(100))
    print(f"Procesados: {len(results)}")
```

---

## Pool Methods

```python
with Pool(4) as pool:
    # map: bloquea, retorna en orden
    results = pool.map(func, iterable)
    
    # map con chunk size
    results = pool.map(func, iterable, chunksize=100)
    
    # imap: lazy iterator (usa menos memoria)
    for result in pool.imap(func, iterable):
        process(result)
    
    # imap_unordered: más rápido, sin orden
    for result in pool.imap_unordered(func, iterable, chunksize=50):
        process(result)
    
    # apply_async: un solo task async
    future = pool.apply_async(func, args=(42,))
    result = future.get(timeout=10)
    
    # starmap: múltiples argumentos
    args = [(1, 2), (3, 4), (5, 6)]
    results = pool.starmap(add, args)
```

---

## ProcessPoolExecutor (concurrent.futures)

```python
from concurrent.futures import ProcessPoolExecutor, as_completed

def process_file(filepath):
    """Procesar archivo pesado."""
    data = load(filepath)
    return analyze(data)

files = ["data1.csv", "data2.csv", "data3.csv"]

with ProcessPoolExecutor(max_workers=4) as executor:
    futures = {executor.submit(process_file, f): f for f in files}
    
    for future in as_completed(futures):
        filepath = futures[future]
        try:
            result = future.result()
            print(f"{filepath}: {result}")
        except Exception as e:
            print(f"{filepath} error: {e}")
```

---

## Shared Memory (Python 3.8+)

```python
from multiprocessing import shared_memory
import numpy as np

# Crear shared memory
data = np.array([1, 2, 3, 4, 5], dtype=np.float64)
shm = shared_memory.SharedMemory(create=True, size=data.nbytes)
shared_array = np.ndarray(data.shape, dtype=data.dtype, buffer=shm.buf)
np.copyto(shared_array, data)

# En otro proceso
existing_shm = shared_memory.SharedMemory(name=shm.name)
shared_data = np.ndarray(data.shape, dtype=data.dtype, buffer=existing_shm.buf)
```

---

## Cuándo Usar

| Escenario | Usar | No usar |
|-----------|------|---------|
| CPU-bound (math, parsing) | ✅ | |
| I/O-bound (HTTP, DB) | | ✅ (usar asyncio) |
| Datos grandes compartidos | Shared memory | Serialización |
| Muchas tareas pequeñas | chunksize alto | Task por task |

---

## Conceptos Relacionados

- [[Shared Memory Python]] - Shared memory
- [[Uvloop and Event Loop Optimization]] - Async para I/O
- [[Python Profiling with cProfile]] - Profiling

---

*"Multiprocessing: true parallelism, no GIL."*
