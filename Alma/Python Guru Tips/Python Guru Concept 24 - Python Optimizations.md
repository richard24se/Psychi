# Python Guru Concept #24: Slots, Interning, and Python Object Optimizations

Python employs many behind-the-scenes optimizations. Knowing them helps you write faster code and understand unexpected behavior.

## Small Integer Caching

```python
# Python caches integers from -5 to 256
a = 256
b = 256
print(a is b)  # True - Same object!

c = 257
d = 257
print(c is d)  # False - Different objects!

# Why? Performance optimization for common values
# (Note: your mileage may vary in REPL vs script)
```

## String Interning

```python
# Simple strings are interned (shared)
a = "hello"
b = "hello"
print(a is b)  # True

# Complex strings are not
c = "hello world!"
d = "hello world!"
print(c is d)  # Usually False

# Force interning
import sys
e = sys.intern("hello world!")
f = sys.intern("hello world!")
print(e is f)  # True

# Useful for keys, identifiers that repeat often
```

## `__slots__` Deep Dive

```python
class Regular:
    def __init__(self, x, y):
        self.x = x
        self.y = y

class Slotted:
    __slots__ = ('x', 'y')
    
    def __init__(self, x, y):
        self.x = x
        self.y = y

import sys

r = Regular(1, 2)
s = Slotted(1, 2)

# Memory comparison
print(sys.getsizeof(r.__dict__))  # ~104 bytes (dict overhead)
print(sys.getsizeof(s))           # ~56 bytes (no dict)

# Speed boost for attribute access too
import timeit
print(timeit.timeit(lambda: r.x, number=1000000))
print(timeit.timeit(lambda: s.x, number=1000000))  # Faster!
```

## Slots Inheritance Gotchas

```python
class Parent:
    __slots__ = ('x',)

class Child(Parent):
    __slots__ = ('y',)  # Only add NEW slots

c = Child()
c.x = 1  # From Parent
c.y = 2  # From Child

# If child doesn't define __slots__, it gets __dict__
class ChildWithDict(Parent):
    pass

d = ChildWithDict()
d.x = 1
d.z = 3  # Works! Has __dict__
```

## Dictionary Key Sharing

```python
# Python 3.3+ optimizes dicts for instances of same class
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

# All Point instances share key storage internally
# Only values are stored separately
p1 = Point(1, 2)
p2 = Point(3, 4)
p3 = Point(5, 6)
# Much less memory than you'd expect!
```

## Tuple Unpacking Optimization

```python
# Python optimizes small tuple operations
a, b = 1, 2  # No actual tuple created (Python 3.8+)
a, b = b, a  # Swap without temp variable

# These are optimized bytecode operations
import dis
dis.dis(compile('a, b = b, a', '', 'exec'))
# ROT_TWO instruction, no tuple allocation!
```

## List Overallocation

```python
import sys

# Lists preallocate space for growth
lst = []
for i in range(100):
    print(f"len={len(lst):3d}, size={sys.getsizeof(lst)}")
    lst.append(i)

# Size jumps in chunks, not linearly
# Pattern: 0, 4, 8, 16, 24, 32, 40, 52, 64...
# Amortizes cost of many appends
```

## Function Locals Optimization

```python
import dis

x = "global"

def with_global():
    return x  # LOAD_GLOBAL - slower

def with_local():
    y = "local"
    return y  # LOAD_FAST - faster

dis.dis(with_global)  # LOAD_GLOBAL
dis.dis(with_local)   # LOAD_FAST

# That's why: for i in range() is fast
# 'i' is a local, accessed via LOAD_FAST
```

## Peephole Optimizations

```python
import dis

# Constant folding
def folded():
    return 60 * 60 * 24  # Computed at compile time!

dis.dis(folded)  # Just loads 86400

# Membership test optimization
def membership():
    return x in [1, 2, 3]  # List converted to frozenset!

dis.dis(membership)  # Uses frozenset for O(1) lookup
```

## `__del__` Performance Impact

```python
# Avoid __del__ when possible
class WithDel:
    def __del__(self):
        pass

class WithoutDel:
    pass

# Objects with __del__:
# - Can prevent garbage collection of cycles
# - Have overhead for destructor bookkeeping
# - Use weakref.finalize instead
```

## Named Tuples vs Classes

```python
from collections import namedtuple
from typing import NamedTuple

# Very memory efficient
Point = namedtuple('Point', ['x', 'y'])

# Type-hinted version (Python 3.6+)
class TypedPoint(NamedTuple):
    x: int
    y: int

# Compared to regular class
import sys
p_nt = Point(1, 2)
p_typed = TypedPoint(1, 2)

print(sys.getsizeof(p_nt))     # ~64 bytes
print(sys.getsizeof(p_typed))  # ~64 bytes
# Much smaller than regular class instances
```

## Why This Matters

Understanding optimizations helps you:
- Write memory-efficient code
- Choose right data structures
- Avoid performance pitfalls
- Debug unexpected behavior
- Make informed tradeoffs

🎓 **Congratulations!** You've completed all 24 Python Guru Concepts!
