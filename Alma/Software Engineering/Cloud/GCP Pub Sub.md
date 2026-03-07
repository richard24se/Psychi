# GCP Pub Sub 📨

> Messaging asíncrono y event streaming con Google Cloud Pub/Sub.

---

## Conceptos

| Concepto | Descripción |
|----------|-------------|
| **Topic** | Canal de mensajes |
| **Subscription** | Consumidor de un topic |
| **Publisher** | Envía mensajes al topic |
| **Subscriber** | Recibe mensajes de subscription |

---

## Python Publisher

```python
from google.cloud import pubsub_v1
import json

publisher = pubsub_v1.PublisherClient()
topic_path = publisher.topic_path('my-project', 'orders')

def publish_order(order):
    data = json.dumps(order).encode('utf-8')
    future = publisher.publish(topic_path, data, order_type=order['type'])
    return future.result()
```

---

## Python Subscriber

```python
from google.cloud import pubsub_v1

subscriber = pubsub_v1.SubscriberClient()
subscription_path = subscriber.subscription_path('my-project', 'orders-sub')

def callback(message):
    data = json.loads(message.data)
    process_order(data)
    message.ack()

streaming_pull = subscriber.subscribe(subscription_path, callback=callback)
streaming_pull.result()  # Blocks
```

---

## Use Cases

| Patrón | Uso |
|--------|-----|
| Event-driven | Microservicios desacoplados |
| Data pipeline | ETL en streaming |
| Fan-out | Un evento → múltiples subscribers |
| Task queue | Procesamiento async |

---

## Conceptos Relacionados

- [[GCP Cloud Run]] - Cloud Run triggers
- [[GCP BigQuery]] - BigQuery streaming
- [[Apache Kafka Fundamentals]] - Kafka alternativa
- [[Event-Driven Architecture]] - Patrones

---

*"Pub/Sub: reliable messaging at any scale."*
