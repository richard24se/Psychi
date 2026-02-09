# Message Broker Patterns 📬

> Patrones para mensajería asíncrona.

---

## Patrones

```
┌─────────────────────────────────────────────────────────────────┐
│                  Message Broker Patterns                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Point-to-Point    │  Pub/Sub           │  Fan-out             │
│  ──────────────    │  ───────           │  ───────             │
│  Producer → Queue  │  Publisher → Topic │  1 message           │
│       → 1 Consumer │       → N Subs     │  → N queues          │
│                                                                  │
│  Request-Reply     │  Dead Letter       │  Competing           │
│  ─────────────     │  ───────────       │  Consumers           │
│  Request → Queue   │  Failed → DLQ      │  ──────────          │
│  Reply → Queue     │  for retry/inspect │  N consumers         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Pub/Sub (Redis)

```python
import redis.asyncio as redis


async def publisher():
    r = redis.Redis()
    await r.publish("events", json.dumps({"type": "order_created"}))


async def subscriber():
    r = redis.Redis()
    pubsub = r.pubsub()
    await pubsub.subscribe("events")
    
    async for message in pubsub.listen():
        if message["type"] == "message":
            event = json.loads(message["data"])
            await process(event)
```

---

## Competing Consumers

```python
# Múltiples workers compiten por mensajes
async def worker(worker_id: int):
    while True:
        # Solo un worker recibe cada mensaje
        message = await queue.get()
        
        try:
            await process(message)
            await queue.ack(message)
        except Exception:
            await queue.nack(message)  # Requeue
```

---

## Dead Letter Queue

```python
MAX_RETRIES = 3

async def process_with_dlq(message):
    retries = message.get("retries", 0)
    
    try:
        await process(message)
    except Exception as e:
        if retries >= MAX_RETRIES:
            await dlq.put(message)  # Dead letter
        else:
            message["retries"] = retries + 1
            await queue.put(message)  # Retry
```

---

## Conceptos Relacionados

- [[RabbitMQ]] - Broker
- [[Apache Kafka]] - Streaming
- [[AWS SQS]] - Cloud queue
- [[Software Engineering]] - Índice

---

*"Decouple with messages."*
