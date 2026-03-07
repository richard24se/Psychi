# Schema Registry 📋

> Gestión de schemas para datos en Kafka y sistemas distribuidos.

---

## Confluent Schema Registry

```python
from confluent_kafka.schema_registry import SchemaRegistryClient
from confluent_kafka.schema_registry.avro import AvroSerializer, AvroDeserializer

schema_registry = SchemaRegistryClient({'url': 'http://localhost:8081'})

# Schema Avro
user_schema = """{
    "type": "record",
    "name": "User",
    "fields": [
        {"name": "id", "type": "int"},
        {"name": "name", "type": "string"},
        {"name": "email", "type": "string"},
        {"name": "age", "type": ["null", "int"], "default": null}
    ]
}"""

serializer = AvroSerializer(schema_registry, user_schema)
deserializer = AvroDeserializer(schema_registry)
```

---

## Compatibility Modes

| Mode | Regla |
|------|-------|
| BACKWARD | Nuevo schema lee datos viejos |
| FORWARD | Viejo schema lee datos nuevos |
| FULL | Ambas direcciones |
| NONE | Sin validación |

---

## Schema Evolution

```json
// v1
{"name": "User", "fields": [
    {"name": "id", "type": "int"},
    {"name": "name", "type": "string"}
]}

// v2 (backward compatible - campo opcional)
{"name": "User", "fields": [
    {"name": "id", "type": "int"},
    {"name": "name", "type": "string"},
    {"name": "email", "type": ["null", "string"], "default": null}
]}
```

---

## Conceptos Relacionados

- [[Apache Kafka Fundamentals]] - Kafka
- [[Kafka Connect and Streams]] - Connect
- [[Data Quality and Testing]] - Quality

---

*"Schema Registry: contract between producers and consumers."*
