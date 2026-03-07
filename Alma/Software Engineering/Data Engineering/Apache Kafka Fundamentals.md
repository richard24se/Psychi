# Apache Kafka Fundamentals 📨

> Plataforma de streaming distribuido para event-driven architectures.

---

## Conceptos

| Concepto | Descripción |
|----------|-------------|
| **Broker** | Servidor que almacena mensajes |
| **Topic** | Categoría de mensajes |
| **Partition** | Subdivisión de un topic (paralelismo) |
| **Producer** | Envía mensajes |
| **Consumer** | Lee mensajes |
| **Consumer Group** | Grupo de consumers que comparten carga |
| **Offset** | Posición del consumer en la partición |

---

## Python Producer

```python
from kafka import KafkaProducer
import json

producer = KafkaProducer(
    bootstrap_servers=['localhost:9092'],
    value_serializer=lambda v: json.dumps(v).encode('utf-8'),
    acks='all',
    retries=3,
)

producer.send('orders', value={'order_id': 123, 'total': 99.99})
producer.flush()
```

---

## Python Consumer

```python
from kafka import KafkaConsumer
import json

consumer = KafkaConsumer(
    'orders',
    bootstrap_servers=['localhost:9092'],
    group_id='order-processor',
    auto_offset_reset='earliest',
    value_deserializer=lambda m: json.loads(m.decode('utf-8')),
    enable_auto_commit=False,
)

for message in consumer:
    process_order(message.value)
    consumer.commit()
```

---

## Kafka vs Alternativas

| Feature | Kafka | RabbitMQ | GCP Pub/Sub | AWS SQS |
|---------|-------|----------|-------------|---------|
| Throughput | Muy alto | Alto | Alto | Medio |
| Retention | Configurable | Hasta consumir | 31 días | 14 días |
| Ordering | Por partición | Por queue | No garantizado | FIFO option |
| Replay | ✅ | ❌ | ✅ (seek) | ❌ |

---

## Conceptos Relacionados

- [[Apache Spark Fundamentals]] - Spark Streaming
- [[GCP Pub Sub]] - Alternativa cloud
- [[Event-Driven Architecture]] - Patrones
- [[Kafka Connect and Streams]] - Conectores

---

*"Kafka: the backbone of real-time data pipelines."*
