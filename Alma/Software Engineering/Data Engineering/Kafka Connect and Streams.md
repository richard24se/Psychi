# Kafka Connect and Streams 🔗

> Conectores y procesamiento de streams con Kafka.

---

## Kafka Connect

```json
{
  "name": "postgres-source",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "db.example.com",
    "database.port": "5432",
    "database.user": "replicator",
    "database.password": "${env:DB_PASSWORD}",
    "database.dbname": "myapp",
    "table.include.list": "public.orders,public.users",
    "topic.prefix": "myapp",
    "slot.name": "debezium",
    "plugin.name": "pgoutput"
  }
}
```

---

## Kafka Streams (Java/Kotlin)

```
Source Topic → Filter → Transform → Aggregate → Sink Topic
```

---

## Python (Faust)

```python
import faust

app = faust.App('myapp', broker='kafka://localhost:9092')

class Order(faust.Record):
    order_id: int
    amount: float
    status: str

orders_topic = app.topic('orders', value_type=Order)

@app.agent(orders_topic)
async def process_orders(orders):
    async for order in orders:
        if order.amount > 1000:
            await high_value_topic.send(value=order)
```

---

## Conceptos Relacionados

- [[Apache Kafka Fundamentals]] - Kafka basics
- [[Data Pipeline Patterns]] - Pipeline patterns
- [[Change Data Capture]] - CDC

---

*"Connect: move data. Streams: process data."*
