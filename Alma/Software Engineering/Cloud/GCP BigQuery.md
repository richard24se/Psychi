# GCP BigQuery 📊

> Data warehouse serverless para análisis a escala de petabytes.

---

## Queries

```sql
-- Query básica
SELECT name, SUM(amount) as total
FROM `project.dataset.orders`
WHERE DATE(created_at) >= '2025-01-01'
GROUP BY name
ORDER BY total DESC
LIMIT 100;

-- Partitioned tables
CREATE TABLE `project.dataset.events`
PARTITION BY DATE(event_time)
CLUSTER BY user_id, event_type
AS SELECT * FROM raw_events;

-- Window functions
SELECT user_id, amount,
  SUM(amount) OVER (PARTITION BY user_id ORDER BY created_at) as running_total,
  ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY amount DESC) as rank
FROM orders;
```

---

## Python Client

```python
from google.cloud import bigquery

client = bigquery.Client()

query = """
SELECT name, COUNT(*) as count
FROM `project.dataset.users`
GROUP BY name
ORDER BY count DESC
"""

results = client.query(query).result()
for row in results:
    print(f"{row.name}: {row.count}")

# Load data
table_ref = client.dataset('dataset').table('users')
job = client.load_table_from_dataframe(df, table_ref)
job.result()  # Wait
```

---

## Conceptos Relacionados

- [[GCP Cloud Run]] - Cloud Run
- [[GCP Pub Sub]] - Pub/Sub
- [[Apache Spark Fundamentals]] - Spark
- [[SQL Query Optimization]] - SQL

---

*"BigQuery: SQL on petabytes, in seconds."*
