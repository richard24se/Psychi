# Builder Pattern 🏗️

> Construcción paso a paso de objetos complejos.

---

## Problema

```python
# ❌ Constructor con muchos parámetros
user = User(
    name="John",
    email="john@example.com",
    age=30,
    address="123 Main St",
    phone=None,
    avatar=None,
    preferences={},
    notifications=True,
    # ... más parámetros
)
```

---

## Solución

```python
from dataclasses import dataclass, field
from typing import Optional


@dataclass
class User:
    name: str
    email: str
    age: Optional[int] = None
    address: Optional[str] = None
    phone: Optional[str] = None
    notifications: bool = True


class UserBuilder:
    def __init__(self):
        self._name = None
        self._email = None
        self._age = None
        self._address = None
        self._phone = None
        self._notifications = True
    
    def name(self, name: str) -> "UserBuilder":
        self._name = name
        return self
    
    def email(self, email: str) -> "UserBuilder":
        self._email = email
        return self
    
    def age(self, age: int) -> "UserBuilder":
        self._age = age
        return self
    
    def with_notifications(self) -> "UserBuilder":
        self._notifications = True
        return self
    
    def build(self) -> User:
        if not self._name or not self._email:
            raise ValueError("Name and email are required")
        
        return User(
            name=self._name,
            email=self._email,
            age=self._age,
            address=self._address,
            phone=self._phone,
            notifications=self._notifications
        )


# Uso fluido
user = (UserBuilder()
    .name("John")
    .email("john@example.com")
    .age(30)
    .with_notifications()
    .build())
```

---

## Pythonic con dataclass

```python
from dataclasses import dataclass, field


@dataclass
class Request:
    url: str
    method: str = "GET"
    headers: dict = field(default_factory=dict)
    body: Optional[dict] = None
    
    def with_header(self, key: str, value: str) -> "Request":
        self.headers[key] = value
        return self


request = Request("https://api.com").with_header("Authorization", "Bearer xxx")
```

---

## Conceptos Relacionados

- [[Factory Pattern]] - Creación
- [[Singleton Pattern]] - Una instancia
- [[Pydantic Deep Dive]] - Validación
- [[Software Engineering]] - Índice

---

*"Build complex objects step by step."*
