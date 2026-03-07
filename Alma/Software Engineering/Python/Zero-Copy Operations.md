# Zero-Copy Operations ⚡

> Transferir datos sin copiar: memoryview, sendfile, y buffer protocol.

---

## memoryview

```python
# ❌ Copia datos
data = b"Hello World" * 1000
chunk = data[500:1000]  # Crea nueva copia

# ✅ Zero-copy con memoryview
data = bytearray(b"Hello World" * 1000)
view = memoryview(data)
chunk = view[500:1000]  # Sin copia, mismo buffer

# Modificar a través del view
view[0:5] = b"HELLO"  # Modifica data original
```

---

## Buffer Protocol

```python
import struct

# ❌ Crear bytes intermedios
def parse_header_bad(data):
    magic = data[0:4]
    version = struct.unpack('I', data[4:8])[0]
    size = struct.unpack('I', data[8:12])[0]
    return magic, version, size

# ✅ Zero-copy parsing
def parse_header_good(data):
    view = memoryview(data)
    magic = bytes(view[0:4])
    version = struct.unpack_from('I', view, 4)[0]
    size = struct.unpack_from('I', view, 8)[0]
    return magic, version, size
```

---

## os.sendfile (Linux)

```python
import os

def send_file_zero_copy(src_path, dest_socket):
    """Enviar archivo sin pasar por userspace."""
    with open(src_path, 'rb') as f:
        offset = 0
        size = os.path.getsize(src_path)
        while offset < size:
            sent = os.sendfile(dest_socket.fileno(), f.fileno(), offset, size - offset)
            offset += sent
```

---

## NumPy Zero-Copy

```python
import numpy as np

# Slicing NumPy es zero-copy (view, no copy)
arr = np.arange(1_000_000)
view = arr[100:200]  # Zero-copy view
view[0] = 999  # Modifica arr original

# Reshape es zero-copy
matrix = arr.reshape(1000, 1000)  # Misma memoria

# Para forzar copia explícita
copy = arr[100:200].copy()
```

---

## Cuándo Importa

| Escenario | Sin Zero-Copy | Con Zero-Copy |
|-----------|---------------|---------------|
| Parse 1GB file | 2GB RAM (original + copia) | 1GB RAM |
| Network buffer | Copy per operation | Direct access |
| Image processing | Allocate per slice | View into buffer |

---

## Conceptos Relacionados

- [[Struct Pack Performance]] - struct packing
- [[Memory Profiling with Memray]] - Profiling
- [[Shared Memory Python]] - IPC

---

*"The fastest copy is the one you don't make."*
