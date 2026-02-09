# Connection Pooling 🏊

> Reutilizar conexiones de base de datos.

---

## Concepto

```
┌─────────────────────────────────────────────────────────────────┐
│                   Connection Pooling                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Sin pool:         Con pool:                                    │
│  ────────          ─────────                                    │
│  Request → Open    Request → Get from pool                      │
│  Query             Query                                        │
│  Close             Return to pool                               │
│  (overhead)        (reutiliza)                                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## SQLAlchemy

```python
from sqlalchemy import create_engine


engine = create_engine(
    "postgresql://user:pass@localhost/db",
    pool_size=5,           # Conexiones base
    max_overflow=10,       # Extras temporales
    pool_timeout=30,       # Espera máxima
    pool_recycle=1800,     # Reciclar cada 30min
    pool_pre_ping=True     # Verificar antes de usar
)


# Async
from sqlalchemy.ext.asyncio import create_async_engine


async_engine = create_async_engine(
    "postgresql+asyncpg://user:pass@localhost/db",
    pool_size=5,
    max_overflow=10
)
```

---

## asyncpg Directo

```python
import asyncpg


pool = await asyncpg.create_pool(
    "postgresql://user:pass@localhost/db",
    min_size=5,
    max_size=20
)

async with pool.acquire() as conn:
    result = await conn.fetch("SELECT * FROM users")
```

---

## Monitoring

```python
# Pool status
print(f"Size: {pool.size()}")
print(f"Checked out: {pool.checkedout()}")
print(f"Overflow: {pool.overflow()}")
```

---

## Best Practices

- `pool_size` = concurrent queries esperadas
- `max_overflow` para picos
- `pool_pre_ping` para detectar conexiones muertas

---

## Conceptos Relacionados

- [[SQLAlchemy Async]] - ORM
- [[PostgreSQL Advanced]] - PostgreSQL
- [[High-Performance Python]] - Performance
- [[Software Engineering]] - Índice

---

*"Don't open, reuse."*
