# Connection Pooling 🏊

> Gestión eficiente de conexiones a base de datos.

---

## PgBouncer

```ini
# pgbouncer.ini
[databases]
myapp = host=postgres port=5432 dbname=myapp

[pgbouncer]
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 25
min_pool_size = 5
reserve_pool_size = 5
```

---

## Pool Modes

| Mode | Descripción | Uso |
|------|-------------|-----|
| **Session** | 1 cliente = 1 conexión | Stateful apps |
| **Transaction** | Pool por transacción | ✅ Más común |
| **Statement** | Pool por statement | Simple queries |

---

## SQLAlchemy Pool

```python
from sqlalchemy import create_engine

engine = create_engine(
    'postgresql://user:pass@localhost/db',
    pool_size=20,
    max_overflow=10,
    pool_timeout=30,
    pool_recycle=1800,
    pool_pre_ping=True,
)
```

---

## Conceptos Relacionados

- [[Connection Pool Management]] - Python pools
- [[PostgreSQL Advanced]] - PostgreSQL
- [[Django ORM Deep Dive]] - Django connections

---

*"Every database connection is expensive. Pool them."*
