# Shared Memory Python 🧩

> Compartir datos entre procesos sin serialización con shared_memory.

---

## SharedMemory Básico

```python
from multiprocessing import shared_memory

# Crear
shm = shared_memory.SharedMemory(create=True, size=1024)
shm.buf[:5] = b"hello"

# Acceder desde otro proceso
existing = shared_memory.SharedMemory(name=shm.name)
print(bytes(existing.buf[:5]))  # b"hello"

# Limpiar
existing.close()
shm.close()
shm.unlink()
```

---

## Con NumPy

```python
import numpy as np
from multiprocessing import shared_memory, Process

def worker(shm_name, shape, dtype):
    """Worker que accede a shared memory."""
    shm = shared_memory.SharedMemory(name=shm_name)
    array = np.ndarray(shape, dtype=dtype, buffer=shm.buf)
    array *= 2  # Modifica in-place
    shm.close()

# Main
data = np.array([1, 2, 3, 4, 5], dtype=np.float64)
shm = shared_memory.SharedMemory(create=True, size=data.nbytes)
shared = np.ndarray(data.shape, dtype=data.dtype, buffer=shm.buf)
np.copyto(shared, data)

p = Process(target=worker, args=(shm.name, data.shape, data.dtype))
p.start()
p.join()

print(shared)  # [2, 4, 6, 8, 10]
shm.close()
shm.unlink()
```

---

## ShareableList

```python
from multiprocessing import shared_memory

sl = shared_memory.ShareableList([1, "hello", 3.14, True])

# Acceder
print(sl[1])  # "hello"

# Desde otro proceso
existing = shared_memory.ShareableList(name=sl.shm.name)
print(existing[0])  # 1

sl.shm.close()
sl.shm.unlink()
```

---

## Shared Memory vs Alternativas

| Método | Velocidad | Complejidad | Uso |
|--------|-----------|-------------|-----|
| shared_memory | ⚡ Más rápida | Media | Datos grandes |
| Queue | Media | Baja | Mensajes |
| Pipe | Rápida | Baja | 2 procesos |
| Manager | Lenta | Baja | Tipos Python |

---

## Conceptos Relacionados

- [[Multiprocessing Pool Patterns]] - Pool
- [[Memory Profiling with Memray]] - Profiling
- [[Python Slots Optimization]] - Memoria

---

*"Zero-copy data sharing between processes."*
