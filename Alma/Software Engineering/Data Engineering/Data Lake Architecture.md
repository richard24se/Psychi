# Data Lake Architecture 🏞️

> Almacenamiento centralizado de datos raw y procesados.

---

## Capas del Data Lake

```
┌──────────────────────────────────────────┐
│              Bronze (Raw)                 │
│  Datos crudos, sin modificar              │
│  Formats: JSON, CSV, Avro, Parquet        │
├──────────────────────────────────────────┤
│              Silver (Clean)               │
│  Datos limpiados y validados              │
│  Deduplicados, tipados                    │
├──────────────────────────────────────────┤
│              Gold (Business)              │
│  Aggregated, ready for analytics          │
│  Marts, KPIs, dashboards                  │
└──────────────────────────────────────────┘
```

---

## Iceberg / Delta Lake

```python
# Delta Lake (PySpark)
df.write.format("delta").mode("overwrite").save("s3://lake/silver/orders")

# Time travel
spark.read.format("delta").option("versionAsOf", 5).load("s3://lake/silver/orders")

# MERGE (upsert)
from delta.tables import DeltaTable

target = DeltaTable.forPath(spark, "s3://lake/silver/orders")
target.alias("t").merge(
    new_data.alias("s"),
    "t.order_id = s.order_id"
).whenMatchedUpdateAll().whenNotMatchedInsertAll().execute()
```

---

## Formatos

| Formato | Lectura | Escritura | Schema | Compression |
|---------|---------|-----------|--------|-------------|
| CSV | Lenta | Rápida | No | Pobre |
| JSON | Lenta | Rápida | Flexible | Pobre |
| Parquet | Rápida | Media | ✅ | Excelente |
| Avro | Media | Rápida | ✅ | Buena |
| ORC | Rápida | Media | ✅ | Excelente |

---

## Conceptos Relacionados

- [[Apache Spark Fundamentals]] - Spark
- [[dbt Data Transformation]] - dbt
- [[GCP BigQuery]] - Warehouse
- [[Data Pipeline Patterns]] - Patterns

---

*"Data Lake: store everything, analyze anything."*
