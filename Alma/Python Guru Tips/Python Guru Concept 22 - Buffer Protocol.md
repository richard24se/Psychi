# Python Guru Concept #22: The Buffer Protocol and Memory Views

The buffer protocol allows Python objects to share raw memory buffers. Memory views provide zero-copy access to this data.

## Why Buffer Protocol Matters

```python
# Without buffer protocol: copying everywhere
data = b"Hello, World!"
new_data = data[7:]  # Creates a copy!

# With memoryview: zero-copy slicing
mv = memoryview(data)
slice_mv = mv[7:]  # No copy! Points to same memory
```

## Memory Views Basics

```python
# Create from bytes, bytearray, array.array, etc.
data = bytearray(b"Hello, World!")
view = memoryview(data)

# Access elements
print(view[0])  # 72 (ord('H'))

# Zero-copy slicing
sub = view[7:12]
print(bytes(sub))  # b'World'

# Modify through view (if source is mutable)
view[0] = ord('J')
print(data)  # bytearray(b'Jello, World!')
```

## Memory View Properties

```python
data = bytearray(b"Hello")
mv = memoryview(data)

# Inspect the memory view
print(mv.format)      # 'B' (unsigned char)
print(mv.itemsize)    # 1
print(mv.nbytes)      # 5
print(mv.readonly)    # False
print(mv.ndim)        # 1
print(mv.shape)       # (5,)
print(mv.strides)     # (1,)
print(mv.contiguous)  # True

# Release memory reference
mv.release()
```

## Multi-Dimensional Views

```python
import array

# Create a 2D-like view
data = array.array('i', range(12))
mv = memoryview(data)

# Reshape to 3x4
mv_2d = mv.cast('i', (3, 4))
print(mv_2d.shape)   # (3, 4)
print(mv_2d[1, 2])   # 6

# Works with numpy too
import numpy as np
arr = np.array([[1, 2], [3, 4]], dtype=np.int32)
mv = memoryview(arr)
print(mv.shape)  # (2, 2)
```

## Implementing Buffer Protocol

```python
class Matrix:
    def __init__(self, rows, cols):
        self.rows = rows
        self.cols = cols
        self.data = array.array('d', [0.0] * (rows * cols))
    
    def __buffer__(self, flags):
        return memoryview(self.data)
    
    def __release_buffer__(self, buffer):
        pass

# Now supports memoryview!
m = Matrix(3, 4)
mv = memoryview(m)
```

## Efficient I/O with Buffer Protocol

```python
# Reading into existing buffer (no copy)
buffer = bytearray(1024)

with open('large_file.bin', 'rb') as f:
    # Read directly into buffer
    bytes_read = f.readinto(buffer)

# Network I/O with buffers
import socket

sock = socket.socket()
# sock.connect(...)
buffer = bytearray(4096)
# sock.recv_into(buffer)  # Zero-copy receive
```

## Working with Structs

```python
import struct

# Binary data
data = bytearray(12)
mv = memoryview(data)

# Pack directly into buffer
struct.pack_into('3i', mv, 0, 1, 2, 3)  # Three ints
print(list(data))

# Unpack from buffer
values = struct.unpack_from('3i', mv, 0)
print(values)  # (1, 2, 3)

# Cast to different type
int_view = mv.cast('i')
print(list(int_view))  # [1, 2, 3]
```

## NumPy and Buffer Protocol

```python
import numpy as np

# NumPy arrays support buffer protocol
arr = np.array([1, 2, 3, 4], dtype=np.int32)

# Create memoryview
mv = memoryview(arr)
print(mv.format)  # 'i'

# Modify through view
mv[0] = 100
print(arr)  # [100, 2, 3, 4]

# Create numpy array from buffer
data = bytearray(b'\x01\x00\x00\x00\x02\x00\x00\x00')
arr2 = np.frombuffer(data, dtype=np.int32)
print(arr2)  # [1, 2]
```

## Performance Benefits

```python
import timeit

data = bytearray(1000000)

def with_copying():
    for i in range(0, len(data), 1000):
        chunk = data[i:i+1000]  # Copy
        _ = sum(chunk)

def with_memoryview():
    mv = memoryview(data)
    for i in range(0, len(data), 1000):
        chunk = mv[i:i+1000]  # No copy
        _ = sum(chunk)

# memoryview is significantly faster for large data
print(timeit.timeit(with_copying, number=100))
print(timeit.timeit(with_memoryview, number=100))
```

## Why This Matters

Buffer protocol enables:
- Zero-copy data processing
- Efficient binary I/O
- Interoperability with NumPy
- High-performance networking
- Memory-efficient data manipulation

Ready for #23?
