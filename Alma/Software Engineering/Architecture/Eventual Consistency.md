# Eventual Consistency ⏳

> Consistencia garantizada eventualmente.

---

## Concepto

```
┌─────────────────────────────────────────────────────────────────┐
│                 Eventual Consistency                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Strong Consistency:                                            │
│  Write → Read siempre ve último write                          │
│                                                                  │
│  Eventual Consistency:                                          │
│  Write → Read puede ver valor viejo temporalmente              │
│       → Eventualmente converge al valor correcto               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Trade-offs (CAP)

```python
# Consistency + Partition Tolerance = sacrificar Availability
# Availability + Partition Tolerance = sacrificar Consistency

# La mayoría de sistemas distribuidos eligen:
# AP (Eventual Consistency) porque particiones son inevitables
```

---

## Implementación

```python
class EventuallyConsistentCache:
    def __init__(self, db, cache, stale_timeout: int = 5):
        self.db = db
        self.cache = cache
        self.stale_timeout = stale_timeout
    
    async def read(self, key: str):
        # Leer de cache (puede estar stale)
        cached = await self.cache.get(key)
        if cached:
            return cached
        
        # Fallback a DB
        value = await self.db.get(key)
        await self.cache.set(key, value, ttl=60)
        return value
    
    async def write(self, key: str, value: dict):
        # Escribir a DB primero
        await self.db.set(key, value)
        
        # Invalidar cache (async, puede demorar)
        asyncio.create_task(self.cache.delete(key))
```

---

## Patterns

- **Read-your-writes**: User siempre ve sus propios writes
- **Monotonic reads**: Nunca ver datos más viejos que antes
- **Causal consistency**: Orden causal preservado

---

## Conceptos Relacionados

- [[CAP Theorem]] - Trade-offs
- [[Database Replication]] - Replication
- [[Distributed Systems Basics]] - Basics
- [[Software Engineering]] - Índice

---

*"Eventually, all nodes agree."*
