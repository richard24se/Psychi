# Hexagonal Architecture 🔷

> Ports & Adapters para desacoplar el dominio.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                    Hexagonal Architecture                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   [REST API]    [CLI]                                           │
│       │          │                                              │
│       └────┬─────┘                                              │
│            │ (Driving Ports)                                    │
│            ▼                                                    │
│     ┌─────────────┐                                            │
│     │   Domain    │  ← Core Business Logic                     │
│     │   (Core)    │                                            │
│     └─────────────┘                                            │
│            │ (Driven Ports)                                    │
│            ▼                                                    │
│       ┌────┴────┐                                              │
│       │         │                                              │
│   [Database] [Email Service]                                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Ports (Interfaces)

```python
# ports/user_repository.py
from abc import ABC, abstractmethod
from domain.user import User


class UserRepository(ABC):
    """Driven port - para persistencia."""
    
    @abstractmethod
    async def get(self, user_id: str) -> User: ...
    
    @abstractmethod
    async def save(self, user: User) -> None: ...


# ports/user_service.py
class UserService(ABC):
    """Driving port - casos de uso."""
    
    @abstractmethod
    async def create_user(self, name: str, email: str) -> User: ...
```

---

## Adapters

```python
# adapters/postgres_user_repository.py
class PostgresUserRepository(UserRepository):
    """Adapter para PostgreSQL."""
    
    def __init__(self, session):
        self.session = session
    
    async def get(self, user_id: str) -> User:
        result = await self.session.execute(
            select(UserModel).where(UserModel.id == user_id)
        )
        return self._to_domain(result.scalar_one())
    
    async def save(self, user: User) -> None:
        model = UserModel(**user.dict())
        self.session.add(model)
        await self.session.commit()


# adapters/fastapi_controller.py
class FastAPIUserController:
    """Driving adapter - HTTP."""
    
    def __init__(self, user_service: UserService):
        self.service = user_service
    
    async def create_user(self, request: CreateUserRequest):
        return await self.service.create_user(request.name, request.email)
```

---

## Conceptos Relacionados

- [[Clean Architecture]] - Similar
- [[Onion Architecture]] - Capas
- [[Dependency Inversion Principle]] - DIP
- [[Software Engineering]] - Índice

---

*"Keep the domain independent."*
