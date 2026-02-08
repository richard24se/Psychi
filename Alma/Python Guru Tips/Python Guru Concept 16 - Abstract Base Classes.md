# Python Guru Concept #16: Abstract Base Classes (ABCs)

ABCs define interfaces in Python, enforcing that subclasses implement required methods while allowing some shared implementation.

## The Problem ABCs Solve

```python
# Duck typing is great, but sometimes you need contracts

def process(handler):
    handler.handle()  # Hope it has handle()!

# ABCs let you be explicit about requirements
```

## Creating an ABC

```python
from abc import ABC, abstractmethod

class DataProcessor(ABC):
    @abstractmethod
    def process(self, data):
        """Process the data. Must be implemented."""
        pass
    
    @abstractmethod
    def validate(self, data):
        """Validate the data. Must be implemented."""
        pass
    
    def run(self, data):
        """Concrete method using abstract ones."""
        if self.validate(data):
            return self.process(data)
        raise ValueError("Invalid data")

# Can't instantiate abstract class
# DataProcessor()  # TypeError!

class CSVProcessor(DataProcessor):
    def process(self, data):
        return data.split(',')
    
    def validate(self, data):
        return ',' in data

processor = CSVProcessor()  # Works!
```

## Abstract Properties

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @property
    @abstractmethod
    def area(self):
        pass
    
    @property
    @abstractmethod
    def perimeter(self):
        pass

class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    @property
    def area(self):
        return self.width * self.height
    
    @property
    def perimeter(self):
        return 2 * (self.width + self.height)
```

## Abstract Class Methods and Static Methods

```python
from abc import ABC, abstractmethod

class Serializer(ABC):
    @classmethod
    @abstractmethod
    def from_string(cls, data: str):
        """Create instance from string."""
        pass
    
    @staticmethod
    @abstractmethod
    def validate_format(data: str) -> bool:
        """Check if string is valid format."""
        pass

class JSONSerializer(Serializer):
    @classmethod
    def from_string(cls, data):
        import json
        return json.loads(data)
    
    @staticmethod
    def validate_format(data):
        import json
        try:
            json.loads(data)
            return True
        except:
            return False
```

## Virtual Subclasses (Register)

```python
from abc import ABC, abstractmethod

class Container(ABC):
    @abstractmethod
    def __contains__(self, item):
        pass

# Register existing class as "virtual subclass"
Container.register(list)
Container.register(set)

# Now this works
isinstance([], Container)  # True

# But doesn't actually check for method!
class Empty:
    pass

Container.register(Empty)
isinstance(Empty(), Container)  # True - no __contains__ check!
```

## __subclasshook__ for Duck Typing

```python
from abc import ABC, abstractmethod

class Iterable(ABC):
    @abstractmethod
    def __iter__(self):
        pass
    
    @classmethod
    def __subclasshook__(cls, C):
        if cls is Iterable:
            if hasattr(C, '__iter__'):
                return True
        return NotImplemented

# Any class with __iter__ is an Iterable
class MyIter:
    def __iter__(self):
        return iter([])

isinstance(MyIter(), Iterable)  # True (without register!)
```

## Collections ABCs

```python
from collections.abc import (
    Iterable, Iterator, Generator,
    Sequence, MutableSequence,
    Mapping, MutableMapping,
    Set, MutableSet,
    Callable, Hashable
)

# Use for type checking
def process_mapping(m: Mapping):
    for key in m:
        print(key, m[key])

# Inherit for minimal implementation
class MySequence(Sequence):
    def __init__(self, data):
        self._data = list(data)
    
    def __getitem__(self, index):
        return self._data[index]
    
    def __len__(self):
        return len(self._data)
    
    # Gets index, count, __contains__, __iter__, __reversed__ for free!

seq = MySequence([1, 2, 3])
print(2 in seq)  # True - __contains__ is provided!
```

## Mixin Pattern with ABCs

```python
from abc import ABC, abstractmethod

class ComparableMixin:
    """Mixin that implements comparison operators."""
    
    @abstractmethod
    def _cmp_key(self):
        """Return comparison key."""
        pass
    
    def __eq__(self, other):
        return self._cmp_key() == other._cmp_key()
    
    def __lt__(self, other):
        return self._cmp_key() < other._cmp_key()
    
    # ... other comparison methods

class Person(ComparableMixin):
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def _cmp_key(self):
        return (self.age, self.name)

p1 = Person("Alice", 30)
p2 = Person("Bob", 25)
print(p1 > p2)  # True
```

## Why This Matters

ABCs enable:
- Explicit interface contracts
- Framework design patterns
- Type checking without strict typing
- Mixins with required methods
- Documentation of intent

Ready for #17?
