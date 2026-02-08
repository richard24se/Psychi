# Python Guru Concept #19: Type Hints Deep Dive

Type hints are more than documentation—they enable static analysis, better IDE support, and can even be used at runtime. Understanding the typing system unlocks powerful patterns.

## Beyond Basic Hints

```python
from typing import List, Dict, Optional, Union, Tuple, Set

# Basic
def greet(name: str) -> str:
    return f"Hello, {name}"

# Collections (Python 3.9+: can use list, dict directly)
def process(items: List[int]) -> Dict[str, List[int]]:
    return {"items": items}

# Optional = Union[X, None]
def find(key: str) -> Optional[str]:
    return None

# Union
def parse(value: Union[str, int]) -> str:
    return str(value)

# Tuple (fixed length with types)
def get_point() -> Tuple[int, int]:
    return (0, 0)
```

## Generics: Type Variables

```python
from typing import TypeVar, Generic, List

T = TypeVar('T')

def first(items: List[T]) -> T:
    return items[0]

# Constrained TypeVar
Numeric = TypeVar('Numeric', int, float)

def add(a: Numeric, b: Numeric) -> Numeric:
    return a + b

# Bound TypeVar
from typing import Sequence

S = TypeVar('S', bound=Sequence)

def length(seq: S) -> int:
    return len(seq)
```

## Generic Classes

```python
from typing import TypeVar, Generic

T = TypeVar('T')

class Stack(Generic[T]):
    def __init__(self) -> None:
        self._items: List[T] = []
    
    def push(self, item: T) -> None:
        self._items.append(item)
    
    def pop(self) -> T:
        return self._items.pop()

# Usage
stack: Stack[int] = Stack()
stack.push(1)
stack.push(2)
value: int = stack.pop()
```

## Callable Types

```python
from typing import Callable

# Function that takes (int, str) and returns bool
Handler = Callable[[int, str], bool]

def apply(handler: Handler, n: int, s: str) -> bool:
    return handler(n, s)

# With *args, **kwargs
from typing import ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')

def decorator(func: Callable[P, R]) -> Callable[P, R]:
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        return func(*args, **kwargs)
    return wrapper
```

## Protocol: Structural Typing

```python
from typing import Protocol

class Drawable(Protocol):
    def draw(self) -> None:
        ...

# No explicit inheritance needed!
class Circle:
    def draw(self) -> None:
        print("Drawing circle")

class Square:
    def draw(self) -> None:
        print("Drawing square")

def render(shape: Drawable) -> None:
    shape.draw()

render(Circle())  # Type-checks correctly
render(Square())  # Also works
```

## Literal and Final

```python
from typing import Literal, Final

# Literal: specific values
def set_mode(mode: Literal["read", "write"]) -> None:
    pass

set_mode("read")   # OK
set_mode("delete")  # Type error!

# Final: cannot be reassigned or overridden
MAX_SIZE: Final = 100
# MAX_SIZE = 200  # Type error!

class Base:
    @final
    def method(self) -> None:
        pass
```

## TypedDict

```python
from typing import TypedDict, Required, NotRequired

class UserDict(TypedDict):
    name: str
    age: int
    email: NotRequired[str]  # Optional key

def process_user(user: UserDict) -> None:
    print(user["name"])
    print(user.get("email", "N/A"))

user: UserDict = {"name": "Alice", "age": 30}
process_user(user)
```

## Runtime Type Checking

```python
from typing import get_type_hints, get_origin, get_args
import typing

def inspect_types(func):
    hints = get_type_hints(func)
    for name, type_ in hints.items():
        print(f"{name}: {type_}")
        
        # Check generic origin
        origin = get_origin(type_)
        if origin is list:
            args = get_args(type_)
            print(f"  List of: {args}")

def example(items: List[int]) -> Dict[str, int]:
    pass

inspect_types(example)
# items: typing.List[int]
#   List of: (<class 'int'>,)
# return: typing.Dict[str, int]
```

## Type Guards

```python
from typing import TypeGuard

def is_string_list(val: list) -> TypeGuard[list[str]]:
    return all(isinstance(x, str) for x in val)

def process(items: list) -> None:
    if is_string_list(items):
        # Type checker knows items is list[str] here
        for s in items:
            print(s.upper())
```

## Self Type (Python 3.11+)

```python
from typing import Self

class Builder:
    def set_name(self, name: str) -> Self:
        self.name = name
        return self
    
    def set_value(self, value: int) -> Self:
        self.value = value
        return self

class AdvancedBuilder(Builder):
    def set_extra(self, extra: str) -> Self:
        self.extra = extra
        return self

# Chaining works with correct types
builder = AdvancedBuilder().set_name("x").set_value(1).set_extra("y")
```

## Why This Matters

Type hints enable:
- Better IDE autocomplete
- Static type checking (mypy, pyright)
- Self-documenting code
- Runtime validation tools
- API contract enforcement

Ready for #20?
