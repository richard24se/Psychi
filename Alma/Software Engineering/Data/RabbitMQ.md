# RabbitMQ 🐰

> Message broker con routing avanzado.

---

## Producer

```python
import pika
import json


connection = pika.BlockingConnection(
    pika.ConnectionParameters('localhost')
)
channel = connection.channel()

# Declarar exchange y queue
channel.exchange_declare(exchange='orders', exchange_type='topic')
channel.queue_declare(queue='order_processing', durable=True)


def publish(routing_key: str, message: dict):
    channel.basic_publish(
        exchange='orders',
        routing_key=routing_key,
        body=json.dumps(message),
        properties=pika.BasicProperties(
            delivery_mode=2  # Persistente
        )
    )


publish('order.created', {'order_id': '123', 'total': 99.99})
```

---

## Consumer

```python
def callback(ch, method, properties, body):
    message = json.loads(body)
    print(f"Received: {message}")
    
    process(message)
    
    ch.basic_ack(delivery_tag=method.delivery_tag)


channel.basic_qos(prefetch_count=1)
channel.basic_consume(
    queue='order_processing',
    on_message_callback=callback
)

channel.start_consuming()
```

---

## Exchange Types

| Type | Routing |
|------|---------|
| `direct` | Exact match |
| `topic` | Pattern match (*.created) |
| `fanout` | Broadcast all |
| `headers` | Header match |

---

## Conceptos Relacionados

- [[Apache Kafka]] - Streaming
- [[Celery Task Queues]] - Task queue
- [[Event-Driven Architecture]] - Eventos
- [[Software Engineering]] - Índice

---

*"Messaging that just works."*
