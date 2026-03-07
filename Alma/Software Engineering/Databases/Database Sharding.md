# Database Sharding 🔪

> Sharding: distribución horizontal de datos entre múltiples bases de datos.

---

## Estrategias

| Estrategia | Descripción | Pro | Contra |
|-----------|-------------|-----|--------|
| **Hash** | hash(key) % N | Distribución uniforme | Re-sharding difícil |
| **Range** | key ranges | Queries por rango | Hot spots |
| **Directory** | Lookup table | Flexible | Single point of failure |
| **Geo** | Por región | Localidad | Desbalance |

---

## Consistent Hashing

```python
import hashlib

class ConsistentHash:
    def __init__(self, nodes, replicas=100):
        self.ring = {}
        self.sorted_keys = []
        for node in nodes:
            for i in range(replicas):
                key = self._hash(f"{node}:{i}")
                self.ring[key] = node
                self.sorted_keys.append(key)
        self.sorted_keys.sort()
    
    def get_node(self, key):
        h = self._hash(key)
        for ring_key in self.sorted_keys:
            if h <= ring_key:
                return self.ring[ring_key]
        return self.ring[self.sorted_keys[0]]
    
    def _hash(self, key):
        return int(hashlib.md5(key.encode()).hexdigest(), 16)
```

---

## Conceptos Relacionados

- [[PostgreSQL Replication]] - Replication
- [[PostgreSQL Advanced]] - PostgreSQL
- [[Redis Data Structures]] - Redis cluster

---

*"Shard when you must, not when you can."*
