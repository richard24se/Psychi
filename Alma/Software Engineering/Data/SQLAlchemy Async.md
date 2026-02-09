# SQLAlchemy Async 🗃️

> ORM asíncrono para Python con tipado completo.

---

## Contenido

1. [Setup](#setup)
2. [Modelos](#modelos)
3. [CRUD](#crud)
4. [Relaciones](#relaciones)
5. [Best Practices](#best-practices)

---

## Setup

```python
# database.py
"""Configuración de base de datos async."""
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
from sqlalchemy.orm import DeclarativeBase
import os


DATABASE_URL = os.getenv("DATABASE_URL", "postgresql+asyncpg://user:pass@localhost/db")

engine = create_async_engine(
    DATABASE_URL,
    echo=True,
    pool_size=5,
    max_overflow=10
)

async_session = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False
)


class Base(DeclarativeBase):
    pass


async def get_session() -> AsyncSession:
    """Dependency para FastAPI."""
    async with async_session() as session:
        yield session
```

---

## Modelos

```python
# models.py
"""Modelos SQLAlchemy."""
from sqlalchemy import String, Integer, ForeignKey, DateTime
from sqlalchemy.orm import Mapped, mapped_column, relationship
from datetime import datetime
from database import Base


class User(Base):
    __tablename__ = "users"
    
    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    name: Mapped[str] = mapped_column(String(100))
    created_at: Mapped[datetime] = mapped_column(default=datetime.utcnow)
    
    # Relación
    posts: Mapped[list["Post"]] = relationship(back_populates="author")


class Post(Base):
    __tablename__ = "posts"
    
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(200))
    content: Mapped[str]
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    
    author: Mapped["User"] = relationship(back_populates="posts")
```

---

## CRUD

```python
# repository.py
"""Repository pattern con SQLAlchemy."""
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from models import User
from typing import Optional, List


class UserRepository:
    """Repository para User."""
    
    def __init__(self, session: AsyncSession):
        self.session = session
    
    async def create(self, email: str, name: str) -> User:
        user = User(email=email, name=name)
        self.session.add(user)
        await self.session.commit()
        await self.session.refresh(user)
        return user
    
    async def get_by_id(self, user_id: int) -> Optional[User]:
        result = await self.session.execute(
            select(User).where(User.id == user_id)
        )
        return result.scalar_one_or_none()
    
    async def get_all(self, skip: int = 0, limit: int = 100) -> List[User]:
        result = await self.session.execute(
            select(User).offset(skip).limit(limit)
        )
        return result.scalars().all()
    
    async def update(self, user_id: int, **kwargs) -> Optional[User]:
        user = await self.get_by_id(user_id)
        if user:
            for key, value in kwargs.items():
                setattr(user, key, value)
            await self.session.commit()
        return user
    
    async def delete(self, user_id: int) -> bool:
        user = await self.get_by_id(user_id)
        if user:
            await self.session.delete(user)
            await self.session.commit()
            return True
        return False
```

---

## Relaciones

```python
# eager_loading.py
"""Carga eager de relaciones."""
from sqlalchemy import select
from sqlalchemy.orm import selectinload, joinedload


# Cargar relación en query separada (N+1 safe)
async def get_users_with_posts(session: AsyncSession):
    result = await session.execute(
        select(User).options(selectinload(User.posts))
    )
    return result.scalars().all()


# JOIN en una sola query
async def get_user_with_posts(session: AsyncSession, user_id: int):
    result = await session.execute(
        select(User)
        .options(joinedload(User.posts))
        .where(User.id == user_id)
    )
    return result.unique().scalar_one_or_none()
```

---

## Best Practices

| Practice | Descripción |
|----------|-------------|
| **Connection pooling** | Configurar pool_size apropiado |
| **Eager loading** | Evitar N+1 con selectinload |
| **expire_on_commit=False** | Evitar lazy loads después de commit |
| **Transactions** | Usar context managers |
| **Indexes** | Crear en columnas de búsqueda |

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - Integración con FastAPI
- [[AsyncIO Deep Dive]] - Operaciones async
- [[Clean Architecture]] - Repository pattern
- [[Software Engineering]] - Índice principal

---

*"SQLAlchemy: The Python SQL toolkit and ORM."*
