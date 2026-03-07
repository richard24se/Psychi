# Data Modeling Dimensional 📐

> Modelado dimensional: star schema, snowflake, slowly changing dimensions.

---

## Star Schema

```
         ┌──────────┐
         │ dim_date  │
         └─────┬────┘
               │
┌──────────┐   │   ┌──────────┐
│dim_product├───┼───┤dim_store │
└──────────┘   │   └──────────┘
               │
         ┌─────┴────┐
         │fact_sales │
         └─────┬────┘
               │
         ┌─────┴────┐
         │dim_customer│
         └──────────┘
```

---

## Fact vs Dimension

| Tipo | Descripción | Ejemplo |
|------|------------|---------|
| **Fact** | Métricas/eventos medibles | Ventas, clicks, transacciones |
| **Dimension** | Contexto descriptivo | Cliente, producto, fecha |

---

## SCD (Slowly Changing Dimensions)

| Tipo | Estrategia | Historial |
|------|-----------|-----------|
| **Type 1** | Overwrite | ❌ No |
| **Type 2** | New row + valid_from/to | ✅ Completo |
| **Type 3** | Column current + previous | Parcial |

```sql
-- SCD Type 2
CREATE TABLE dim_customer (
    surrogate_key SERIAL PRIMARY KEY,
    customer_id INT,
    name VARCHAR(100),
    email VARCHAR(200),
    valid_from TIMESTAMP,
    valid_to TIMESTAMP DEFAULT '9999-12-31',
    is_current BOOLEAN DEFAULT true
);
```

---

## Conceptos Relacionados

- [[dbt Data Transformation]] - dbt
- [[GCP BigQuery]] - BigQuery
- [[Data Lake Architecture]] - Data Lake
- [[SQL Query Optimization]] - SQL

---

*"Good models make good analytics possible."*
