# Apache Kafka 📨

> Plataforma de streaming distribuido.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                         Kafka Cluster                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Producer  →  Topic (Partitions)  →  Consumer Group             │
│                    ↓                                            │
│         Partition 0: [msg1, msg2, msg3]                        │
│         Partition 1: [msg4, msg5]                              │
│         Partition 2: [msg6, msg7, msg8]                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Producer

```python
from kafka import KafkaProducer
import json

producer = KafkaProducer(
    bootstrap_servers=['localhost:9092'],
    value_serializer=lambda v: json.dumps(v).encode('utf-8'),
    key_serializer=lambda k: k.encode('utf-8') if k else None
)


def send_event(topic: str, key: str, value: dict):
    future = producer.send(topic, key=key, value=value)
    future.get(timeout=10)  # Bloquear hasta confirmación


send_event('orders', 'order-123', {'status': 'created', 'total': 99.99})
producer.flush()
```

---

## Consumer

```python
from kafka import KafkaConsumer

consumer = KafkaConsumer(
    'orders',
    bootstrap_servers=['localhost:9092'],
    group_id='order-processor',
    value_deserializer=lambda m: json.loads(m.decode('utf-8')),
    auto_offset_reset='earliest'
)

for message in consumer:
    print(f"Key: {message.key}, Value: {message.value}")
    process_order(message.value)
```

---

## Conceptos Relacionados

- [[RabbitMQ]] - Message broker tradicional
- [[Event-Driven Architecture]] - Arquitectura
- [[Redis Pub/Sub]] - Alternativa simple
- [[Software Engineering]] - Índice

---

*"Distributed streaming platform."*
