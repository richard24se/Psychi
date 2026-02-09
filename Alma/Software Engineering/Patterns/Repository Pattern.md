# Repository Pattern 📦

> Abstracción de acceso a datos del dominio.

---

## Problema

```python
# ❌ Lógica de negocio mezclada con acceso a datos
class UserService:
    def get_active_users(self):
        # SQL directo en servicio
        result = db.execute("SELECT * FROM users WHERE active = true")
        return [User(**row) for row in result]
```

---

## Solución

```python
# repository.py
"""Repository pattern con SQLAlchemy async."""
from abc import ABC, abstractmethod
from typing import Generic, TypeVar, Optional, List
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
import logging

logger = logging.getLogger(__name__)

T = TypeVar("T")


class Repository(ABC, Generic[T]):
    """Interface de repositorio genérico."""
    
    @abstractmethod
    async def get_by_id(self, id: int) -> Optional[T]:
        pass
    
    @abstractmethod
    async def get_all(self, skip: int = 0, limit: int = 100) -> List[T]:
        pass
    
    @abstractmethod
    async def add(self, entity: T) -> T:
        pass
    
    @abstractmethod
    async def update(self, entity: T) -> T:
        pass
    
    @abstractmethod
    async def delete(self, id: int) -> bool:
        pass


class SQLAlchemyRepository(Repository[T]):
    """Implementación SQLAlchemy."""
    
    def __init__(self, session: AsyncSession, model_class):
        self.session = session
        self.model_class = model_class
    
    async def get_by_id(self, id: int) -> Optional[T]:
        result = await self.session.execute(
            select(self.model_class).where(self.model_class.id == id)
        )
        return result.scalar_one_or_none()
    
    async def get_all(self, skip: int = 0, limit: int = 100) -> List[T]:
        result = await self.session.execute(
            select(self.model_class).offset(skip).limit(limit)
        )
        return result.scalars().all()
    
    async def add(self, entity: T) -> T:
        self.session.add(entity)
        await self.session.commit()
        await self.session.refresh(entity)
        logger.info(f"Created {self.model_class.__name__} {entity.id}")
        return entity
    
    async def update(self, entity: T) -> T:
        await self.session.commit()
        await self.session.refresh(entity)
        return entity
    
    async def delete(self, id: int) -> bool:
        entity = await self.get_by_id(id)
        if entity:
            await self.session.delete(entity)
            await self.session.commit()
            return True
        return False


class UserRepository(SQLAlchemyRepository):
    """Repositorio específico de usuarios."""
    
    def __init__(self, session: AsyncSession):
        super().__init__(session, User)
    
    async def get_by_email(self, email: str) -> Optional[User]:
        result = await self.session.execute(
            select(User).where(User.email == email)
        )
        return result.scalar_one_or_none()
    
    async def get_active(self) -> List[User]:
        result = await self.session.execute(
            select(User).where(User.active == True)
        )
        return result.scalars().all()
```

---

## Unit of Work

```python
# unit_of_work.py
"""Unit of Work para transacciones."""
from contextlib import asynccontextmanager


class UnitOfWork:
    """Coordina transacciones entre repositorios."""
    
    def __init__(self, session_factory):
        self.session_factory = session_factory
    
    async def __aenter__(self):
        self.session = self.session_factory()
        self.users = UserRepository(self.session)
        self.orders = OrderRepository(self.session)
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            await self.rollback()
        await self.session.close()
    
    async def commit(self):
        await self.session.commit()
    
    async def rollback(self):
        await self.session.rollback()


# Uso
async def create_order(user_id: int, items: list):
    async with UnitOfWork(session_factory) as uow:
        user = await uow.users.get_by_id(user_id)
        order = Order(user_id=user.id, items=items)
        await uow.orders.add(order)
        await uow.commit()
        return order
```

---

## Conceptos Relacionados

- [[Clean Architecture]] - Capas de dominio
- [[SQLAlchemy Async]] - Implementación ORM
- [[Dependency Inversion Principle]] - Abstracciones
- [[Software Engineering]] - Índice principal

---

*"Mediate between domain and data mapping layers."*
