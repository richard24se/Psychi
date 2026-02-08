# Python Guru Concept #11: Memory Management and Garbage Collection

Python manages memory automatically, but understanding how enables you to write memory-efficient code and debug memory leaks.

## Reference Counting

```python
import sys

a = [1, 2, 3]
print(sys.getrefcount(a))  # 2 (a + getrefcount's reference)

b = a  # Reference count increases
print(sys.getrefcount(a))  # 3

del b  # Reference count decreases
print(sys.getrefcount(a))  # 2

# When refcount hits 0, object is immediately deallocated
```

## The Problem: Circular References

```python
class Node:
    def __init__(self):
        self.ref = None

# Creates a reference cycle
a = Node()
b = Node()
a.ref = b
b.ref = a

del a
del b
# Objects still exist! Each references the other
# Reference counting alone can't free these
```

## Generational Garbage Collection

```python
import gc

# Python uses generational GC for cycles
# Generation 0: New objects (collected most frequently)
# Generation 1: Survived one collection
# Generation 2: Long-lived objects (collected rarely)

# Force garbage collection
gc.collect()

# Get collection thresholds
print(gc.get_threshold())  # (700, 10, 10)
# Collect gen 0 after 700 allocations
# Collect gen 1 after 10 gen 0 collections
# Collect gen 2 after 10 gen 1 collections
```

## Debugging Memory Issues

```python
import gc

# Enable GC debugging
gc.set_debug(gc.DEBUG_LEAK)

# Find all objects of a type
all_lists = [obj for obj in gc.get_objects() if isinstance(obj, list)]

# Get objects referring to something
gc.get_referrers(my_object)

# Get objects referenced by something
gc.get_referents(my_object)
```

## Memory Profiling

```python
import tracemalloc

tracemalloc.start()

# Your code here
data = [i ** 2 for i in range(100000)]

snapshot = tracemalloc.take_snapshot()
top_stats = snapshot.statistics('lineno')

for stat in top_stats[:5]:
    print(stat)
```

## `__slots__`: Memory Optimization

```python
# Normal class uses __dict__
class Normal:
    def __init__(self, x, y):
        self.x = x
        self.y = y

# ~152 bytes per instance (Python 3.10+)

# Slots avoids __dict__
class Slotted:
    __slots__ = ['x', 'y']
    
    def __init__(self, x, y):
        self.x = x
        self.y = y

# ~56 bytes per instance - 3x smaller!

import sys
print(sys.getsizeof(Normal(1, 2)))
print(sys.getsizeof(Slotted(1, 2)))
```

## Weak References

```python
import weakref

class ExpensiveObject:
    pass

obj = ExpensiveObject()
weak_ref = weakref.ref(obj)

print(weak_ref())  # <ExpensiveObject object>

del obj
print(weak_ref())  # None - object was garbage collected

# WeakValueDictionary for caches
cache = weakref.WeakValueDictionary()
```

## Memory-Efficient Patterns

```python
# Use generators instead of lists
def process_large_file(filename):
    with open(filename) as f:
        for line in f:  # Lazy iteration
            yield line.strip()

# Use __slots__ for many instances
# Use arrays instead of lists for numbers
import array
nums = array.array('i', range(1000))  # Compact integer storage

# Use memoryview for slicing without copying
data = bytearray(1000000)
view = memoryview(data)[1000:2000]  # No copy!
```

## The `del` Statement

```python
# del doesn't delete objects!
# It removes the name binding

a = [1, 2, 3]
b = a
del a  # Removes 'a', but list still exists via 'b'

# Object deleted only when refcount == 0
del b  # Now list is garbage collected
```

## Memory Leaks in Python

```python
# Common causes:
# 1. Circular references with __del__
class Leaky:
    def __del__(self):
        print("deleted")

a = Leaky()
b = Leaky()
a.other = b
b.other = a
# Old GC couldn't collect cycles with __del__
# Python 3.4+ handles this, but avoid anyway

# 2. Forgotten callbacks/observers
# 3. Growing caches without limits
# 4. C extension memory not tracked
```

## Why This Matters

Understanding memory management helps you:
- Write memory-efficient code
- Debug memory leaks
- Choose appropriate data structures
- Optimize for performance
- Work with large datasets

Ready for #12?
