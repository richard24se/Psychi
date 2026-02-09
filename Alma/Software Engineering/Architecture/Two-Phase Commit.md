# Two-Phase Commit 2PC 🔐

> Transacciones distribuidas atómicas.

---

## Concepto

```
┌─────────────────────────────────────────────────────────────────┐
│                   Two-Phase Commit                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Phase 1: Prepare                                               │
│  ────────────────                                               │
│  Coordinator ──→ "Prepare?"                                     │
│  DB1 ──→ "Ready" (locks resources)                             │
│  DB2 ──→ "Ready" (locks resources)                             │
│                                                                  │
│  Phase 2: Commit                                                │
│  ───────────────                                                │
│  Coordinator ──→ "Commit!" (if all ready)                      │
│  DB1 ──→ Commits                                               │
│  DB2 ──→ Commits                                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Pseudocódigo

```python
class TwoPhaseCommit:
    def __init__(self, participants: list):
        self.participants = participants
    
    async def execute(self, transaction):
        # Phase 1: Prepare
        votes = await asyncio.gather(*[
            p.prepare(transaction) 
            for p in self.participants
        ])
        
        if all(votes):
            # Phase 2: Commit
            await asyncio.gather(*[
                p.commit(transaction)
                for p in self.participants
            ])
            return True
        else:
            # Rollback
            await asyncio.gather(*[
                p.rollback(transaction)
                for p in self.participants
            ])
            return False
```

---

## Problemas

| Problema | Consecuencia |
|----------|--------------|
| Coordinator fails | Participants stuck |
| Blocking | Resources locked |
| Synchronous | High latency |

---

## Alternativa: Saga

```python
# Sagas: serie de transacciones locales con compensaciones
# Ver [[Saga Pattern]]
```

---

## Conceptos Relacionados

- [[Saga Pattern]] - Alternative
- [[Distributed Systems Basics]] - Distributed
- [[Database Transactions]] - Transactions
- [[Software Engineering]] - Índice

---

*"All commit or all rollback."*
