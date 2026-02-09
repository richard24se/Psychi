# Python Type Hints Advanced 🏷️

> Typing avanzado para código más seguro.

---

## Generics

```python
from typing import TypeVar, Generic, List


T = TypeVar('T')


class Repository(Generic[T]):
    def __init__(self):
        self._items: List[T] = []
    
    def add(self, item: T) -> None:
        self._items.append(item)
    
    def get_all(self) -> List[T]:
        return self._items


class User: pass
class Order: pass

user_repo: Repository[User] = Repository()
order_repo: Repository[Order] = Repository()
```

---

## Protocol

```python
from typing import Protocol


class Renderable(Protocol):
    def render(self) -> str: ...


class Button:
    def render(self) -> str:
        return "<button>Click</button>"


class Input:
    def render(self) -> str:
        return "<input />"


def display(item: Renderable) -> None:
    print(item.render())


# Duck typing con type safety
display(Button())  # ✓
display(Input())   # ✓
```

---

## Union, Optional, Literal

```python
from typing import Union, Optional, Literal


Status = Literal["pending", "active", "completed"]


def process(
    value: Union[str, int],
    status: Status,
    callback: Optional[callable] = None
) -> dict:
    ...


# Python 3.10+
def process(value: str | int) -> dict:
    ...
```

---

## TypedDict

```python
from typing import TypedDict, NotRequired


class UserDict(TypedDict):
    id: str
    name: str
    email: str
    age: NotRequired[int]


user: UserDict = {"id": "1", "name": "John", "email": "j@e.com"}
```

---

## Conceptos Relacionados

- [[Pydantic Deep Dive]] - Runtime validation
- [[Mypy]] - Type checker
- [[Dataclasses]] - Data structures
- [[Software Engineering]] - Índice

---

*"Types are documentation that runs."*
