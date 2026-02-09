# Database Transactions 💾

> ACID y manejo de transacciones.

---

## ACID Properties

```
┌─────────────────────────────────────────────────────────────────┐
│                      ACID Properties                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Atomicity     │  Consistency   │  Isolation     │ Durability   │
│  ─────────     │  ───────────   │  ─────────     │ ──────────   │
│  All or        │  Valid state   │  Concurrent    │ Committed    │
│  nothing       │  always        │  isolation     │ = permanent  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## SQLAlchemy Async

```python
from sqlalchemy.ext.asyncio import AsyncSession


async def transfer_funds(session: AsyncSession, from_id: str, to_id: str, amount: float):
    async with session.begin():
        # Todo en una transacción
        from_account = await session.get(Account, from_id)
        to_account = await session.get(Account, to_id)
        
        if from_account.balance < amount:
            raise ValueError("Insufficient funds")
        
        from_account.balance -= amount
        to_account.balance += amount
        
        # Commit automático si no hay error
        # Rollback automático en excepción
```

---

## Context Manager

```python
from contextlib import asynccontextmanager


@asynccontextmanager
async def transaction(session: AsyncSession):
    try:
        yield session
        await session.commit()
    except Exception:
        await session.rollback()
        raise


async def create_order(session: AsyncSession, order_data: dict):
    async with transaction(session):
        order = Order(**order_data)
        session.add(order)
        
        for item in order_data["items"]:
            session.add(OrderItem(order=order, **item))
```

---

## Isolation Levels

```python
from sqlalchemy import text


async with session.begin():
    await session.execute(text("SET TRANSACTION ISOLATION LEVEL SERIALIZABLE"))
    # Queries
```

---

## Conceptos Relacionados

- [[SQLAlchemy Async]] - ORM
- [[PostgreSQL Advanced]] - PostgreSQL
- [[Saga Pattern]] - Distributed
- [[Software Engineering]] - Índice

---

*"ACID keeps your data safe."*
