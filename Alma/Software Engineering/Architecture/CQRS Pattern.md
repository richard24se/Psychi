# CQRS Pattern 📊

> Command Query Responsibility Segregation.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                         CQRS Pattern                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│    Commands (Write)              Queries (Read)                 │
│         ↓                             ↓                         │
│    Command Handler              Query Handler                   │
│         ↓                             ↓                         │
│    Write Model     ──sync──→    Read Model                      │
│    (Normalized)    (events)     (Denormalized)                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Commands

```python
from dataclasses import dataclass
from abc import ABC, abstractmethod


@dataclass
class CreateOrderCommand:
    user_id: str
    items: list
    total: float


class CommandHandler(ABC):
    @abstractmethod
    async def handle(self, command): ...


class CreateOrderHandler(CommandHandler):
    def __init__(self, write_repo, event_bus):
        self.write_repo = write_repo
        self.event_bus = event_bus
    
    async def handle(self, cmd: CreateOrderCommand):
        order = Order(user_id=cmd.user_id, items=cmd.items)
        await self.write_repo.save(order)
        
        await self.event_bus.publish(OrderCreatedEvent(order.id))
        return order.id
```

---

## Queries

```python
@dataclass
class GetOrderQuery:
    order_id: str


class GetOrderHandler:
    def __init__(self, read_repo):
        self.read_repo = read_repo
    
    async def handle(self, query: GetOrderQuery):
        # Lee de modelo optimizado para lectura
        return await self.read_repo.get_order_view(query.order_id)
```

---

## Sync Read Model

```python
class OrderProjection:
    """Mantiene read model actualizado."""
    
    async def on_order_created(self, event: OrderCreatedEvent):
        await self.read_db.insert({
            "order_id": event.order_id,
            "status": "created",
            "created_at": event.timestamp
        })
```

---

## Conceptos Relacionados

- [[Event Sourcing]] - Complementario
- [[Event-Driven Architecture]] - Eventos
- [[Domain Driven Design]] - DDD
- [[Software Engineering]] - Índice

---

*"Separate reads from writes."*
