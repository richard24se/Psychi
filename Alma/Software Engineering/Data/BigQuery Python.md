# BigQuery Python 📊

> Data warehouse de Google Cloud.

---

## Setup

```bash
pip install google-cloud-bigquery pandas-gbq
```

```python
from google.cloud import bigquery


client = bigquery.Client(project="my-project")
```

---

## Queries

```python
# Query simple
query = """
SELECT name, COUNT(*) as count
FROM `project.dataset.users`
WHERE created_at > @date
GROUP BY name
ORDER BY count DESC
LIMIT 10
"""

job_config = bigquery.QueryJobConfig(
    query_parameters=[
        bigquery.ScalarQueryParameter("date", "DATE", "2024-01-01")
    ]
)

results = client.query(query, job_config=job_config)

for row in results:
    print(f"{row.name}: {row.count}")
```

---

## Pandas Integration

```python
import pandas as pd


# Query a DataFrame
df = client.query(query).to_dataframe()

# DataFrame a BigQuery
df.to_gbq(
    destination_table="project.dataset.table",
    project_id="my-project",
    if_exists="append"
)
```

---

## Load Data

```python
from google.cloud.bigquery import LoadJobConfig, WriteDisposition


job_config = LoadJobConfig(
    source_format=bigquery.SourceFormat.NEWLINE_DELIMITED_JSON,
    write_disposition=WriteDisposition.WRITE_APPEND
)

# Desde archivo
with open("data.json", "rb") as f:
    job = client.load_table_from_file(
        f,
        "project.dataset.table",
        job_config=job_config
    )
    job.result()  # Wait

# Desde DataFrame
job = client.load_table_from_dataframe(df, "project.dataset.table")
```

---

## Conceptos Relacionados

- [[GCP Overview]] - GCP services
- [[PostgreSQL Advanced]] - SQL
- [[ETL Patterns]] - Pipelines
- [[Software Engineering]] - Índice

---

*"Analyze petabytes in seconds."*
