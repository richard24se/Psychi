# Data Mesh 🕸️

> Arquitectura de datos descentralizada por dominios.

---

## Principios

| Principio | Descripción |
|-----------|-------------|
| **Domain Ownership** | Cada dominio posee sus datos |
| **Data as a Product** | Datos con SLA, docs, calidad |
| **Self-Serve Platform** | Infraestructura compartida |
| **Federated Governance** | Estándares globales, ejecución local |

---

## Data Mesh vs Data Lake

| Aspecto | Data Lake | Data Mesh |
|---------|-----------|-----------|
| Ownership | Equipo central | Por dominio |
| Governance | Centralizada | Federada |
| Scaling | Scale platform | Scale teams |
| Knowledge | Central team | Domain experts |

---

## Data Product

```yaml
# data-product.yaml
name: customer-360
domain: customer
owner: customer-team@example.com
sla:
  freshness: 1h
  availability: 99.9%
schema:
  format: parquet
  location: s3://data-products/customer-360/
quality:
  tests:
    - unique: customer_id
    - not_null: [email, name]
    - freshness: < 1 hour
documentation: https://docs.example.com/customer-360
```

---

## Conceptos Relacionados

- [[Data Lake Architecture]] - Data Lake
- [[Data Governance]] - Governance
- [[Data Pipeline Patterns]] - Patterns

---

*"Data Mesh: scale your data org, not just your data platform."*
