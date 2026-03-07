# Event-Driven Architecture 📡

> Arquitectura basada en eventos para sistemas desacoplados.

---

## Patrones

| Patrón | Descripción |
|--------|-------------|
| **Event Notification** | Notificar que algo pasó |
| **Event-Carried State** | Evento con toda la data |
| **Event Sourcing** | Estado = secuencia de eventos |
| **CQRS** | Separar comandos/queries |

---

## Event Sourcing

```python
class OrderAggregate:
    def __init__(self):
        self.events = []
        self.status = None
    
    def create(self, order_id, items):
        self._apply(OrderCreated(order_id=order_id, items=items))
    
    def ship(self):
        if self.status != 'confirmed':
            raise ValueError("Cannot ship unconfirmed order")
        self._apply(OrderShipped(shipped_at=datetime.utcnow()))
    
    def _apply(self, event):
        self.events.append(event)
        self._handle(event)
    
    def _handle(self, event):
        if isinstance(event, OrderCreated):
            self.status = 'created'
        elif isinstance(event, OrderShipped):
            self.status = 'shipped'
```

---

## Event Bus

```python
class EventBus:
    def __init__(self):
        self._handlers = {}
    
    def subscribe(self, event_type, handler):
        self._handlers.setdefault(event_type, []).append(handler)
    
    async def publish(self, event):
        for handler in self._handlers.get(type(event), []):
            await handler(event)

# Usage
bus = EventBus()
bus.subscribe(OrderCreated, send_confirmation_email)
bus.subscribe(OrderCreated, update_inventory)
bus.subscribe(OrderCreated, notify_warehouse)
```

---

## Conceptos Relacionados

- [[Apache Kafka Fundamentals]] - Kafka
- [[GCP Pub Sub]] - Pub/Sub
- [[Cloud Architecture Patterns]] - Patterns
- [[Saga Pattern]] - Transacciones distribuidas

---

*"Events: the universal language of distributed systems."*
