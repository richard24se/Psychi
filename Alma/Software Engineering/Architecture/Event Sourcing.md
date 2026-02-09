# Event Sourcing 📜

> Almacenar cambios como eventos inmutables.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                     Event Sourcing                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Command ───→ Aggregate ───→ Events ───→ Event Store           │
│                                  │                              │
│                              Projections ───→ Read Models       │
│                                                                  │
│  Account History:                                               │
│  [Created] → [Deposited $100] → [Withdrawn $30] → [...]        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Events

```python
from dataclasses import dataclass
from datetime import datetime
from abc import ABC


@dataclass
class Event(ABC):
    timestamp: datetime
    aggregate_id: str


@dataclass
class AccountCreated(Event):
    owner_name: str


@dataclass
class MoneyDeposited(Event):
    amount: float


@dataclass
class MoneyWithdrawn(Event):
    amount: float
```

---

## Aggregate

```python
class Account:
    def __init__(self):
        self.id = None
        self.balance = 0
        self.events = []
    
    def apply(self, event: Event):
        """Apply event to state."""
        if isinstance(event, AccountCreated):
            self.id = event.aggregate_id
        elif isinstance(event, MoneyDeposited):
            self.balance += event.amount
        elif isinstance(event, MoneyWithdrawn):
            self.balance -= event.amount
        
        self.events.append(event)
    
    @classmethod
    def from_events(cls, events: list) -> "Account":
        """Reconstruct from event history."""
        account = cls()
        for event in events:
            account.apply(event)
        return account
```

---

## Event Store

```python
class EventStore:
    def __init__(self):
        self.events = {}  # aggregate_id -> [events]
    
    def append(self, aggregate_id: str, events: list):
        if aggregate_id not in self.events:
            self.events[aggregate_id] = []
        self.events[aggregate_id].extend(events)
    
    def get_events(self, aggregate_id: str) -> list:
        return self.events.get(aggregate_id, [])
```

---

## Conceptos Relacionados

- [[CQRS Pattern]] - CQRS
- [[Domain Driven Design]] - DDD
- [[Event-Driven Architecture]] - Eventos
- [[Software Engineering]] - Índice

---

*"The truth is in the events."*
