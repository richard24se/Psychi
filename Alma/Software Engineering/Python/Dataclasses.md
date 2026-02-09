# Dataclasses 📊

> Clases de datos simplificadas en Python.

---

## Básico

```python
from dataclasses import dataclass, field
from typing import List, Optional


@dataclass
class User:
    name: str
    email: str
    age: int
    active: bool = True
    roles: List[str] = field(default_factory=list)


# Automáticamente genera:
# __init__, __repr__, __eq__

user = User(name="John", email="john@e.com", age=30)
print(user)  # User(name='John', email='john@e.com', age=30, active=True, roles=[])
```

---

## Frozen (Immutable)

```python
@dataclass(frozen=True)
class Point:
    x: float
    y: float


p = Point(1.0, 2.0)
# p.x = 3.0  ❌ FrozenInstanceError
```

---

## Post-Init

```python
@dataclass
class Order:
    items: List[dict]
    total: float = field(init=False)
    
    def __post_init__(self):
        self.total = sum(item['price'] for item in self.items)


order = Order(items=[{"price": 10}, {"price": 20}])
print(order.total)  # 30
```

---

## Field Options

```python
from dataclasses import dataclass, field


@dataclass
class Config:
    # No incluir en __init__
    id: str = field(init=False, default_factory=lambda: str(uuid.uuid4()))
    
    # No incluir en __repr__
    password: str = field(repr=False)
    
    # No comparar
    timestamp: float = field(compare=False, default_factory=time.time)
    
    # Metadata
    api_key: str = field(metadata={"env": "API_KEY"})
```

---

## vs Pydantic

| Dataclass | Pydantic |
|-----------|----------|
| Stdlib | External |
| No validation | Full validation |
| Faster init | JSON serialization |

---

## Conceptos Relacionados

- [[Pydantic Deep Dive]] - Validation
- [[Type Hints Advanced]] - Types
- [[Clean Architecture]] - Models
- [[Software Engineering]] - Índice

---

*"Less boilerplate, more data."*
