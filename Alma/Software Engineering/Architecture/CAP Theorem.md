# CAP Theorem ⚖️

> Consistencia, Disponibilidad, Tolerancia a Particiones.

---

## El Teorema

```
┌─────────────────────────────────────────────────────────────────┐
│                        CAP Theorem                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                    Consistency (C)                               │
│                         /\                                       │
│                        /  \                                      │
│                       /    \                                     │
│           CP Systems /      \ CA Systems                        │
│                     /        \                                   │
│                    /          \                                  │
│    Partition ─────────────────────── Availability               │
│    Tolerance (P)  AP Systems        (A)                         │
│                                                                  │
│    Solo puedes tener 2 de 3 en un sistema distribuido           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Sistemas

| Tipo | Características | Ejemplos |
|------|-----------------|----------|
| **CP** | Consistencia + Partición | MongoDB, HBase |
| **AP** | Disponibilidad + Partición | Cassandra, DynamoDB |
| **CA** | Consistencia + Disponibilidad | PostgreSQL (single node) |

---

## En la Práctica

```python
# Eventual Consistency
async def update_user(user_id: str, data: dict):
    # Actualizar primary
    await primary_db.update(user_id, data)
    
    # Replicar async (eventual consistency)
    await publish_event("user.updated", {"user_id": user_id, "data": data})
```

---

## Conceptos Relacionados

- [[Distributed Systems Basics]] - Fundamentos
- [[Eventual Consistency]] - Patrón
- [[Database Replication]] - Replicación
- [[Software Engineering]] - Índice

---

*"Pick two: Consistency, Availability, Partition Tolerance."*
