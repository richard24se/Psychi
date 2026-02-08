# Python Guru Concept #12: The Data Model (Dunder Methods)

Python's "magic" methods (double-underscore or "dunder" methods) define how objects behave with operators, built-in functions, and language constructs. Mastering them lets you create Pythonic, intuitive APIs.

## Object Lifecycle

```python
class LifeCycle:
    def __new__(cls, *args, **kwargs):
        print("Creating instance")
        return super().__new__(cls)
    
    def __init__(self, value):
        print("Initializing instance")
        self.value = value
    
    def __del__(self):
        print("Destroying instance")

obj = LifeCycle(42)
# Creating instance
# Initializing instance
del obj
# Destroying instance
```

## String Representations

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def __repr__(self):
        # For developers - unambiguous, ideally eval-able
        return f"Person({self.name!r}, {self.age!r})"
    
    def __str__(self):
        # For users - readable
        return f"{self.name}, {self.age} years old"
    
    def __format__(self, spec):
        if spec == 'short':
            return self.name
        return str(self)

p = Person("Alice", 30)
print(repr(p))        # Person('Alice', 30)
print(str(p))         # Alice, 30 years old
print(f"{p:short}")   # Alice
```

## Comparison Operations

```python
from functools import total_ordering

@total_ordering  # Implements all comparisons from __eq__ and __lt__
class Version:
    def __init__(self, major, minor):
        self.major = major
        self.minor = minor
    
    def __eq__(self, other):
        return (self.major, self.minor) == (other.major, other.minor)
    
    def __lt__(self, other):
        return (self.major, self.minor) < (other.major, other.minor)
    
    def __hash__(self):
        return hash((self.major, self.minor))

v1 = Version(1, 0)
v2 = Version(2, 0)
print(v1 < v2)   # True
print(v1 <= v2)  # True (from @total_ordering)
```

## Arithmetic Operations

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
    
    def __radd__(self, other):
        # Handles: other + self
        return self.__add__(other)
    
    def __iadd__(self, other):
        # Handles: self += other
        self.x += other.x
        self.y += other.y
        return self
    
    def __mul__(self, scalar):
        return Vector(self.x * scalar, self.y * scalar)
    
    def __rmul__(self, scalar):
        return self.__mul__(scalar)
    
    def __neg__(self):
        return Vector(-self.x, -self.y)

v1 = Vector(1, 2)
v2 = Vector(3, 4)
v3 = v1 + v2      # __add__
v4 = 3 * v1       # __rmul__
v5 = -v1          # __neg__
```

## Container Protocol

```python
class Deck:
    ranks = list('23456789') + ['10', 'J', 'Q', 'K', 'A']
    suits = '♠♥♦♣'
    
    def __init__(self):
        self.cards = [r + s for s in self.suits for r in self.ranks]
    
    def __len__(self):
        return len(self.cards)
    
    def __getitem__(self, index):
        return self.cards[index]
    
    def __setitem__(self, index, value):
        self.cards[index] = value
    
    def __delitem__(self, index):
        del self.cards[index]
    
    def __contains__(self, item):
        return item in self.cards
    
    def __iter__(self):
        return iter(self.cards)

deck = Deck()
print(len(deck))        # 52
print(deck[0])          # 2♠
print('A♠' in deck)     # True
for card in deck[:3]:   # Slicing works!
    print(card)
```

## Callable Objects

```python
class Multiplier:
    def __init__(self, factor):
        self.factor = factor
    
    def __call__(self, value):
        return value * self.factor

double = Multiplier(2)
print(double(5))    # 10
print(double(100))  # 200

# Check if callable
callable(double)  # True
```

## Context Managers (Revisited)

```python
class Timer:
    def __enter__(self):
        import time
        self.start = time.time()
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        import time
        self.elapsed = time.time() - self.start
        return False  # Don't suppress exceptions

with Timer() as t:
    sum(range(1000000))
print(f"Took {t.elapsed:.2f}s")
```

## Attribute Access

```python
class DynamicAttributes:
    def __getattr__(self, name):
        # Called when attribute not found normally
        return f"No attribute: {name}"
    
    def __setattr__(self, name, value):
        # Called on all attribute assignments
        print(f"Setting {name} = {value}")
        super().__setattr__(name, value)
    
    def __delattr__(self, name):
        print(f"Deleting {name}")
        super().__delattr__(name)
    
    def __getattribute__(self, name):
        # Called on ALL attribute access (use carefully!)
        print(f"Accessing {name}")
        return super().__getattribute__(name)
```

## Why This Matters

Dunder methods let you:
- Create intuitive, Pythonic APIs
- Make objects work with operators
- Integrate with Python's built-ins
- Implement protocols (iterator, context manager, etc.)
- Write cleaner, more expressive code

Ready for #13?
