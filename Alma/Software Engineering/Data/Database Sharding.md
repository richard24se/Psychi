# Database Sharding 🔀

> Escalar bases de datos horizontalmente.

---

## Concepto

```
┌─────────────────────────────────────────────────────────────────┐
│                     Database Sharding                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  App → Router → Shard 1 (users A-M)                             │
│             → Shard 2 (users N-Z)                               │
│             → Shard 3 (overflow)                                │
│                                                                  │
│  Sharding Keys:                                                 │
│  • Hash-based: hash(user_id) % num_shards                       │
│  • Range-based: A-M, N-Z                                        │
│  • Geographic: US, EU, APAC                                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Hash Sharding

```python
def get_shard(user_id: str, num_shards: int = 4) -> int:
    return hash(user_id) % num_shards


def get_connection(user_id: str):
    shard = get_shard(user_id)
    return connections[f"shard_{shard}"]


async def save_user(user_id: str, data: dict):
    conn = get_connection(user_id)
    await conn.execute("INSERT INTO users ...", data)
```

---

## SQLAlchemy Router

```python
class ShardRouter:
    def __init__(self, shards: dict):
        self.shards = shards
    
    def get_engine(self, shard_key: str):
        shard_id = hash(shard_key) % len(self.shards)
        return self.shards[shard_id]


# Uso
router = ShardRouter({
    0: create_engine("postgresql://shard0"),
    1: create_engine("postgresql://shard1"),
})

engine = router.get_engine(user_id)
```

---

## Challenges

| Challenge | Solution |
|-----------|----------|
| Cross-shard queries | Minimize, use cache |
| Rebalancing | Consistent hashing |
| Transactions | Saga pattern |

---

## Conceptos Relacionados

- [[Distributed Systems Basics]] - Distributed
- [[CAP Theorem]] - Trade-offs
- [[PostgreSQL Advanced]] - PostgreSQL
- [[Software Engineering]] - Índice

---

*"Divide data to multiply capacity."*
