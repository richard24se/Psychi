# Stream Processing Patterns 🌊

> Patrones para procesamiento de datos en tiempo real.

---

## Windowing

| Window Type | Descripción |
|------------|-------------|
| **Tumbling** | Fixed size, non-overlapping |
| **Sliding** | Fixed size, overlapping |
| **Session** | Gaps-based, variable size |
| **Global** | All events in one window |

---

## Exactly-Once Semantics

| Semántica | Descripción |
|-----------|-------------|
| **At-most-once** | Puede perder mensajes |
| **At-least-once** | Puede duplicar |
| **Exactly-once** | Ni pierde ni duplica |

```python
# Idempotent consumer (exactly-once effect)
def process_message(msg):
    msg_id = msg['id']
    if redis.sismember('processed', msg_id):
        return  # Already processed
    
    with db.transaction():
        save_to_db(msg)
        redis.sadd('processed', msg_id)
    
    consumer.commit()
```

---

## Backpressure

```python
import asyncio
from asyncio import Semaphore

semaphore = Semaphore(100)  # Max 100 concurrent

async def process_with_backpressure(stream):
    async for event in stream:
        async with semaphore:
            await process_event(event)
```

---

## Conceptos Relacionados

- [[Apache Kafka Fundamentals]] - Kafka
- [[Apache Spark Fundamentals]] - Spark Streaming
- [[Event-Driven Architecture]] - Events

---

*"In streaming, time is everything."*
