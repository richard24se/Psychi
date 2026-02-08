# Python Guru Concept #21: The Hashability Contract

Hashability is fundamental to how Python implements sets and dictionaries. Understanding the rules prevents subtle bugs and enables custom hashable objects.

## What is Hashability?

```python
# An object is hashable if:
# 1. It has a __hash__ method
# 2. It has an __eq__ method
# 3. hash(a) == hash(b) whenever a == b
# 4. The hash never changes during object's lifetime

hash(42)        # Works
hash("hello")   # Works
hash((1, 2))    # Works
hash([1, 2])    # TypeError: unhashable type: 'list'
```

## The Hash-Equality Contract

```python
# RULE: Equal objects MUST have equal hashes
a = "hello"
b = "hello"
print(a == b)               # True
print(hash(a) == hash(b))   # True - Required!

# But unequal objects CAN have equal hashes (collision)
print(hash(1) == hash(1.0))  # True
print(1 == 1.0)              # True - So this is fine

# What about different objects with same hash but not equal?
# That's fine too - collision handling
```

## Why Lists Aren't Hashable

```python
# Lists are mutable, so their hash could change
lst = [1, 2, 3]
# If we could hash...
# d = {lst: "value"}
# lst.append(4)  # Hash would change!
# d[lst]  # Would fail to find it!

# Tuples are immutable, so they're hashable
t = (1, 2, 3)
d = {t: "value"}  # Works
```

## Custom Hashable Classes

```python
class Point:
    def __init__(self, x, y):
        self._x = x  # Use private to suggest immutability
        self._y = y
    
    @property
    def x(self):
        return self._x
    
    @property
    def y(self):
        return self._y
    
    def __eq__(self, other):
        if not isinstance(other, Point):
            return NotImplemented
        return self._x == other._x and self._y == other._y
    
    def __hash__(self):
        return hash((self._x, self._y))

# Now works as dict key or in sets
points = {Point(1, 2): "A", Point(3, 4): "B"}
unique_points = {Point(1, 2), Point(1, 2), Point(3, 4)}
print(len(unique_points))  # 2
```

## Default Hashing Behavior

```python
class DefaultHash:
    pass

obj1 = DefaultHash()
obj2 = DefaultHash()

# Default: hash based on id (memory address)
print(hash(obj1) != hash(obj2))  # True
print(obj1 == obj2)              # False (identity comparison)

# If you define __eq__, Python sets __hash__ to None!
class WithEq:
    def __eq__(self, other):
        return True

# hash(WithEq())  # TypeError: unhashable type
```

## Making Mutable Objects Unhashable

```python
class MutableConfig:
    def __init__(self, settings):
        self.settings = settings
    
    def __eq__(self, other):
        return self.settings == other.settings
    
    __hash__ = None  # Explicitly unhashable

config = MutableConfig({'debug': True})
# {config: "value"}  # TypeError: unhashable type
```

## Hashable Frozen Classes

```python
from dataclasses import dataclass

# Mutable dataclass - not hashable
@dataclass
class MutablePoint:
    x: int
    y: int

# Frozen dataclass - hashable
@dataclass(frozen=True)
class FrozenPoint:
    x: int
    y: int

# frozen makes it immutable AND hashable
points = {FrozenPoint(1, 2), FrozenPoint(1, 2)}
print(len(points))  # 1
```

## Hash Caching for Performance

```python
class CachedHash:
    def __init__(self, data):
        self._data = tuple(data)
        self._hash = None
    
    def __hash__(self):
        if self._hash is None:
            self._hash = hash(self._data)
        return self._hash
    
    def __eq__(self, other):
        return self._data == other._data
```

## Dictionary Key Lookup Internals

```python
# Dict lookup process:
# 1. Compute hash(key)
# 2. Use hash to find bucket
# 3. Compare key == stored_key (handles collisions)

class DebugDict(dict):
    def __getitem__(self, key):
        print(f"Looking up key with hash: {hash(key)}")
        return super().__getitem__(key)

d = DebugDict({1: 'a', 1.0: 'b'})  # 1 == 1.0, so only one entry!
print(d)  # {1: 'b'} - Second value overwrote first
```

## Common Pitfalls

```python
# Pitfall 1: Mutable attributes
class BadHash:
    def __init__(self, items):
        self.items = items  # Mutable list!
    
    def __hash__(self):
        return hash(tuple(self.items))
    
    def __eq__(self, other):
        return self.items == other.items

obj = BadHash([1, 2, 3])
s = {obj}
obj.items.append(4)  # Hash changed!
print(obj in s)  # May return False!

# Pitfall 2: Inconsistent hash/eq
class InconsistentHash:
    def __hash__(self):
        return 1  # Same hash for all
    def __eq__(self, other):
        return False  # But never equal
# Technically valid but defeats purpose of hashing
```

## Why This Matters

Understanding hashability lets you:
- Create custom dictionary keys
- Implement proper equality
- Avoid subtle set/dict bugs
- Design immutable value objects
- Optimize data structure usage

Ready for #22?
