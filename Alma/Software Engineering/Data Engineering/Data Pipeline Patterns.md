# Data Pipeline Patterns 🔄

> Patrones de diseño para data pipelines robustos.

---

## Batch vs Streaming vs Micro-Batch

| Patrón | Latencia | Complejidad | Uso |
|--------|----------|------------|-----|
| **Batch** | Horas | Baja | ETL nocturno |
| **Micro-batch** | Minutos | Media | Near real-time |
| **Streaming** | Segundos | Alta | Real-time |

---

## Lambda Architecture

```
                  ┌─────── Batch Layer ──────── Batch Views ─┐
Raw Data ────────►│                                          ├──► Query
                  └─────── Speed Layer ──────── RT Views ────┘
```

---

## Kappa Architecture

```
Raw Data → Kafka → Stream Processing → Serving Layer → Query
```

---

## ETL vs ELT

| | ETL | ELT |
|---|-----|-----|
| Transform | Antes de cargar | Después de cargar |
| Tool | Airflow + Python | dbt + SQL |
| Data Lake | No necesario | Sí |
| Flexibility | Menor | Mayor |
| Cost | Compute externo | Warehouse compute |

---

## Idempotencia

```python
def idempotent_load(data, table, partition_date):
    """Load idempotente: puede re-ejecutar sin duplicar."""
    # 1. Borrar partición existente
    db.execute(f"DELETE FROM {table} WHERE date = '{partition_date}'")
    # 2. Insertar datos frescos
    db.bulk_insert(table, data)
    # Resultado: misma data sin importar cuántas veces se ejecute
```

---

## Conceptos Relacionados

- [[Apache Airflow]] - Orchestration
- [[Apache Spark Fundamentals]] - Processing
- [[Apache Kafka Fundamentals]] - Streaming
- [[dbt Data Transformation]] - ELT

---

*"The best pipeline is the one that's boring and reliable."*
