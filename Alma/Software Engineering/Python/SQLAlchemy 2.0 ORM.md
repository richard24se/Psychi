# SQLAlchemy 2.0 ORM 🗃️

> SQLAlchemy 2.0: ORM moderno con type hints y async.

---

## Models

```python
from sqlalchemy import String, ForeignKey
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))
    email: Mapped[str] = mapped_column(String(255), unique=True)
    posts: Mapped[list["Post"]] = relationship(back_populates="author")

class Post(Base):
    __tablename__ = "posts"
    
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(200))
    author_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    author: Mapped["User"] = relationship(back_populates="posts")
```

---

## Queries (2.0 style)

```python
from sqlalchemy import select

stmt = select(User).where(User.email == "r@example.com")
user = session.execute(stmt).scalar_one_or_none()

# Join
stmt = select(User, Post).join(Post).where(Post.title.contains("Python"))
results = session.execute(stmt).all()
```

---

## Async

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession

engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/db")

async with AsyncSession(engine) as session:
    result = await session.execute(select(User))
    users = result.scalars().all()
```

---

## Conceptos Relacionados

- [[PostgreSQL Advanced]] - PostgreSQL
- [[FastAPI Deep Dive]] - FastAPI
- [[Database Migrations Strategy]] - Alembic

---

*"SQLAlchemy 2.0: Pythonic database access."*
