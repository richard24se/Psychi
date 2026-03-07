# Struct Pack Performance 📦

> Serialización binaria eficiente con struct para protocolos y archivos binarios.

---

## struct Básico

```python
import struct

# Pack (Python → bytes)
data = struct.pack('!I H 4s', 12345, 80, b'HTTP')
# '!' = network byte order, 'I' = uint32, 'H' = uint16, '4s' = 4-char string

# Unpack (bytes → Python)
value, port, proto = struct.unpack('!I H 4s', data)
```

---

## Format Characters

| Char | Tipo C | Python | Bytes |
|------|--------|--------|-------|
| `b/B` | char/uchar | int | 1 |
| `h/H` | short/ushort | int | 2 |
| `i/I` | int/uint | int | 4 |
| `q/Q` | long long | int | 8 |
| `f` | float | float | 4 |
| `d` | double | float | 8 |
| `s` | char[] | bytes | N |
| `?` | _Bool | bool | 1 |

---

## struct.Struct (Pre-compilado)

```python
# Pre-compilar formato para reutilizar
header_fmt = struct.Struct('!I I H')

# 2-5x más rápido que struct.pack/unpack
data = header_fmt.pack(1, 1024, 80)
values = header_fmt.unpack(data)

# Con buffer
header_fmt.pack_into(buffer, offset, 1, 1024, 80)
values = header_fmt.unpack_from(buffer, offset)
```

---

## Protocolo Binario Real

```python
class PacketHeader:
    FORMAT = struct.Struct('!B B H I')  # type, flags, length, seq
    SIZE = FORMAT.size  # 8 bytes
    
    def __init__(self, ptype, flags, length, seq):
        self.ptype = ptype
        self.flags = flags
        self.length = length
        self.seq = seq
    
    def to_bytes(self):
        return self.FORMAT.pack(self.ptype, self.flags, self.length, self.seq)
    
    @classmethod
    def from_bytes(cls, data):
        return cls(*cls.FORMAT.unpack(data[:cls.SIZE]))

# Uso
header = PacketHeader(1, 0x03, 256, 42)
raw = header.to_bytes()  # 8 bytes
parsed = PacketHeader.from_bytes(raw)
```

---

## Benchmark: struct vs JSON

| Operación | JSON | struct | Mejora |
|-----------|------|--------|--------|
| Serialize | 2.5μs | 0.15μs | 17x |
| Deserialize | 3.0μs | 0.12μs | 25x |
| Size (mismos datos) | 150B | 24B | 6x |

---

## Conceptos Relacionados

- [[Zero-Copy Operations]] - Zero-copy
- [[Go JSON and Serialization]] - JSON en Go
- [[Python Profiling with cProfile]] - Profiling

---

*"When JSON is too slow, struct is your friend."*
