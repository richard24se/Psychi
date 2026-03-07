# Clean Architecture 🏛️

> Arquitectura limpia: separación de responsabilidades y dependencias.

---

## Capas

```
┌─────────────────────────────────────────┐
│           Frameworks & Drivers           │
│  (Web, DB, External Services, UI)        │
├─────────────────────────────────────────┤
│           Interface Adapters             │
│  (Controllers, Gateways, Presenters)     │
├─────────────────────────────────────────┤
│           Use Cases (Application)        │
│  (Business logic orchestration)          │
├─────────────────────────────────────────┤
│           Entities (Domain)              │
│  (Business rules, value objects)         │
└─────────────────────────────────────────┘
```

> **Dependency Rule**: Dependencies point inward. Domain never depends on infrastructure.

---

## Python Example

```python
# domain/entities.py
@dataclass
class User:
    id: str
    name: str
    email: str

# domain/repositories.py (interface)
class UserRepository(ABC):
    @abstractmethod
    def get_by_id(self, user_id: str) -> User: ...

# application/use_cases.py
class GetUserUseCase:
    def __init__(self, user_repo: UserRepository):
        self.user_repo = user_repo
    
    def execute(self, user_id: str) -> User:
        user = self.user_repo.get_by_id(user_id)
        if not user:
            raise UserNotFound(user_id)
        return user

# infrastructure/repositories.py
class PostgresUserRepository(UserRepository):
    def get_by_id(self, user_id: str) -> User:
        row = self.db.query("SELECT * FROM users WHERE id = %s", (user_id,))
        return User(**row) if row else None
```

---

## Conceptos Relacionados

- [[Hexagonal Architecture]] - Ports & Adapters
- [[SOLID Principles]] - SOLID

---

*"Architecture is about intent, not frameworks."*
