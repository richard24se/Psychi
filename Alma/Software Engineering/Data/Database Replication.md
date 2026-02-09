# Database Replication 🔄

> Copias de datos para alta disponibilidad.

---

## Tipos

```
┌─────────────────────────────────────────────────────────────────┐
│                   Replication Types                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Master-Slave         │  Master-Master                          │
│  ────────────         │  ─────────────                          │
│  Writes → Master      │  Writes → Any                           │
│  Reads  → Slaves      │  Conflict resolution                    │
│                                                                  │
│  Synchronous          │  Asynchronous                           │
│  ───────────          │  ────────────                           │
│  Strong consistency   │  Eventual consistency                   │
│  Higher latency       │  Lower latency                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Read Replica

```python
from sqlalchemy import create_engine


# Engines
write_engine = create_engine("postgresql://master:5432/db")
read_engines = [
    create_engine("postgresql://replica1:5432/db"),
    create_engine("postgresql://replica2:5432/db"),
]


def get_read_engine():
    return random.choice(read_engines)


async def get_user(user_id: str):
    engine = get_read_engine()
    return await engine.execute("SELECT * FROM users WHERE id = ?", user_id)


async def create_user(data: dict):
    # Siempre usa master para writes
    return await write_engine.execute("INSERT INTO users ...", data)
```

---

## PostgreSQL Streaming

```sql
-- En Master
CREATE ROLE replica REPLICATION LOGIN PASSWORD 'password';

-- pg_hba.conf
host replication replica replica_ip/32 md5
```

```bash
# En Replica
pg_basebackup -h master -D /var/lib/postgresql/data -U replica -P
```

---

## Lag Monitoring

```python
async def check_replica_lag():
    result = await replica.execute("""
        SELECT EXTRACT(EPOCH FROM (now() - pg_last_xact_replay_timestamp()))
    """)
    lag_seconds = result.scalar()
    
    if lag_seconds > 10:
        logger.warning(f"Replica lag: {lag_seconds}s")
```

---

## Conceptos Relacionados

- [[Database Sharding]] - Sharding
- [[CAP Theorem]] - Trade-offs
- [[PostgreSQL Advanced]] - PostgreSQL
- [[Software Engineering]] - Índice

---

*"Replicate for reads and reliability."*
