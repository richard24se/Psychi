# Change Data Capture 📸

> CDC para replicar cambios de base de datos en real-time.

---

## Debezium

```json
{
  "name": "postgres-cdc",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "postgres",
    "database.port": "5432",
    "database.dbname": "myapp",
    "table.include.list": "public.orders",
    "topic.prefix": "cdc",
    "slot.name": "debezium_slot",
    "plugin.name": "pgoutput"
  }
}
```

---

## Evento CDC

```json
{
  "before": {"id": 1, "status": "pending", "amount": 99.99},
  "after":  {"id": 1, "status": "shipped", "amount": 99.99},
  "op": "u",
  "ts_ms": 1706745600000,
  "source": {"table": "orders", "db": "myapp"}
}
```

| op | Operación |
|----|-----------|
| `c` | Create (INSERT) |
| `u` | Update |
| `d` | Delete |
| `r` | Read (snapshot) |

---

## Flujo

```
PostgreSQL → WAL → Debezium → Kafka → Consumer → Data Lake
```

---

## Conceptos Relacionados

- [[Apache Kafka Fundamentals]] - Kafka
- [[Kafka Connect and Streams]] - Connect
- [[Data Pipeline Patterns]] - Patterns
- [[Data Lake Architecture]] - Data Lake

---

*"CDC: every database change, captured in real-time."*
