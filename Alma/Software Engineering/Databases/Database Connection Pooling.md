# Database Connection Pooling 🏊

> Gestión eficiente de conexiones a base de datos.

---

## SQLAlchemy Pool

```python
from sqlalchemy import create_engine

engine = create_engine(
    "postgresql://user:pass@localhost/db",
    pool_size=20,          # Max persistent connections
    max_overflow=10,       # Extra connections allowed
    pool_timeout=30,       # Wait time for connection
    pool_recycle=1800,     # Recycle connections after 30min
    pool_pre_ping=True,    # Test connection before use
)
```

---

## PgBouncer

```ini
; pgbouncer.ini
[databases]
mydb = host=postgres port=5432 dbname=mydb

[pgbouncer]
listen_port = 6432
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 20
```

---

## Pool Modes

| Mode | Descripción | Uso |
|------|------------|-----|
| Session | 1 conn per client | Legacy apps |
| Transaction | Share between txns | ✅ Most apps |
| Statement | Share per statement | Read-only |

---

## Conceptos Relacionados

- [[PostgreSQL Advanced]] - PostgreSQL
- [[SQLAlchemy 2.0 ORM]] - SQLAlchemy
- [[FastAPI Deep Dive]] - FastAPI

---

*"Pool your connections, save your database."*
