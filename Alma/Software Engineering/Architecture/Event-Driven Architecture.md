# Event-Driven Architecture 📡

> Arquitectura basada en producción y consumo de eventos.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                    Event-Driven Architecture                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Producer  →  Event Bus (Kafka/RabbitMQ)  →  Consumer           │
│      ↓              ↓                            ↓               │
│  Emit Event    Route/Store              Process & React          │
│                                                                  │
│  ┌──────────┐   ┌──────────────────┐   ┌──────────────┐        │
│  │ Order    │   │ order.created    │   │ Inventory    │        │
│  │ Service  │ → │ order.paid       │ → │ Service      │        │
│  └──────────┘   │ order.shipped    │   ├──────────────┤        │
│                 └──────────────────┘   │ Email Svc    │        │
│                                        ├──────────────┤        │
│                                        │ Analytics    │        │
│                                        └──────────────┘        │
└─────────────────────────────────────────────────────────────────┘
```

---

## Event Model

```python
# events.py
"""Definición de eventos."""
from pydantic import BaseModel
from datetime import datetime
from uuid import uuid4
from typing import Any
import json


class Event(BaseModel):
    """Evento base."""
    id: str = None
    type: str
    timestamp: datetime = None
    source: str
    data: dict
    metadata: dict = {}
    
    def __init__(self, **data):
        if "id" not in data:
            data["id"] = str(uuid4())
        if "timestamp" not in data:
            data["timestamp"] = datetime.utcnow()
        super().__init__(**data)
    
    def to_json(self) -> str:
        return self.model_dump_json()
    
    @classmethod
    def from_json(cls, json_str: str) -> "Event":
        return cls(**json.loads(json_str))


# Eventos específicos
class OrderCreatedEvent(Event):
    type: str = "order.created"
    
    def __init__(self, order_id: str, user_id: str, items: list, total: float):
        super().__init__(
            source="order-service",
            data={
                "order_id": order_id,
                "user_id": user_id,
                "items": items,
                "total": total
            }
        )


class OrderPaidEvent(Event):
    type: str = "order.paid"


class OrderShippedEvent(Event):
    type: str = "order.shipped"
```

---

## Publisher

```python
# publisher.py
"""Event publisher con Redis Pub/Sub."""
import redis.asyncio as redis
import logging

logger = logging.getLogger(__name__)


class EventPublisher:
    """Publica eventos a Redis."""
    
    def __init__(self, redis_url: str):
        self.redis = redis.from_url(redis_url)
    
    async def publish(self, event: Event) -> None:
        """Publica evento al canal correspondiente."""
        channel = event.type.split(".")[0]  # "order" from "order.created"
        
        await self.redis.publish(channel, event.to_json())
        logger.info(f"Published {event.type}: {event.id}")
    
    async def close(self):
        await self.redis.close()


# Uso
publisher = EventPublisher("redis://localhost:6379")

event = OrderCreatedEvent(
    order_id="123",
    user_id="456",
    items=[{"sku": "PROD-1", "qty": 2}],
    total=99.99
)
await publisher.publish(event)
```

---

## Consumer

```python
# consumer.py
"""Event consumer con handlers."""
import redis.asyncio as redis
from typing import Callable, Dict
import asyncio
import logging

logger = logging.getLogger(__name__)


class EventConsumer:
    """Consume eventos de Redis."""
    
    def __init__(self, redis_url: str):
        self.redis = redis.from_url(redis_url)
        self.handlers: Dict[str, Callable] = {}
    
    def on(self, event_type: str):
        """Decorator para registrar handlers."""
        def decorator(func: Callable):
            self.handlers[event_type] = func
            return func
        return decorator
    
    async def handle(self, event: Event):
        """Procesa evento con handler registrado."""
        handler = self.handlers.get(event.type)
        if handler:
            await handler(event)
        else:
            logger.warning(f"No handler for {event.type}")
    
    async def start(self, channels: list[str]):
        """Inicia consumo de canales."""
        pubsub = self.redis.pubsub()
        await pubsub.subscribe(*channels)
        
        logger.info(f"Listening on {channels}")
        
        async for message in pubsub.listen():
            if message["type"] == "message":
                event = Event.from_json(message["data"])
                await self.handle(event)


# Definir handlers
consumer = EventConsumer("redis://localhost:6379")


@consumer.on("order.created")
async def handle_order_created(event: Event):
    logger.info(f"Processing order {event.data['order_id']}")
    # Reservar inventario, enviar confirmación, etc.


@consumer.on("order.paid")
async def handle_order_paid(event: Event):
    logger.info(f"Order paid: {event.data['order_id']}")
    # Preparar envío


# Iniciar
await consumer.start(["order", "payment"])
```

---

## Conceptos Relacionados

- [[Microservices Patterns]] - Arquitectura de servicios
- [[Redis Caching]] - Pub/Sub con Redis
- [[Celery Task Queues]] - Procesamiento async
- [[Software Engineering]] - Índice principal

---

*"React to events, not commands."*
