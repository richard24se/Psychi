# dbt Data Transformation 🔄

> Transformación de datos con dbt (data build tool).

---

## Conceptos

| Concepto | Descripción |
|----------|-------------|
| **Model** | SELECT que genera tabla/view |
| **Source** | Tabla raw de origen |
| **Seed** | CSV cargado como tabla |
| **Test** | Validación de datos |
| **Snapshot** | Slowly Changing Dimension |

---

## Model Básico

```sql
-- models/marts/customers.sql
{{ config(materialized='table') }}

WITH orders AS (
    SELECT * FROM {{ ref('stg_orders') }}
),

customers AS (
    SELECT * FROM {{ ref('stg_customers') }}
)

SELECT
    c.customer_id,
    c.name,
    c.email,
    COUNT(o.order_id) AS total_orders,
    SUM(o.amount) AS lifetime_value,
    MIN(o.created_at) AS first_order_date,
    MAX(o.created_at) AS last_order_date
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY 1, 2, 3
```

---

## Estructura

```
dbt_project/
├── dbt_project.yml
├── models/
│   ├── staging/
│   │   ├── stg_orders.sql
│   │   └── stg_customers.sql
│   └── marts/
│       ├── customers.sql
│       └── revenue.sql
├── tests/
│   └── assert_positive_revenue.sql
├── seeds/
│   └── country_codes.csv
└── macros/
    └── cents_to_dollars.sql
```

---

## Comandos

```bash
dbt run                    # Ejecutar todos los models
dbt run --select customers # Solo un model
dbt test                   # Ejecutar tests
dbt build                  # Run + test
dbt docs generate          # Generar documentación
dbt docs serve             # Servir docs
```

---

## Tests

```yaml
# models/schema.yml
models:
  - name: customers
    columns:
      - name: customer_id
        tests: [unique, not_null]
      - name: email
        tests: [unique, not_null]
      - name: lifetime_value
        tests:
          - accepted_values:
              values: ['>= 0']
```

---

## Conceptos Relacionados

- [[Apache Airflow]] - Orchestration
- [[GCP BigQuery]] - BigQuery + dbt
- [[Data Pipeline Patterns]] - Patterns
- [[SQL Query Optimization]] - SQL

---

*"dbt: analytics engineering done right."*
