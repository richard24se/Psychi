# Python ETL Patterns 🐍

> Patrones ETL en Python: pandas, polars, y async.

---

## Pandas ETL

```python
import pandas as pd
import logging

logger = logging.getLogger(__name__)

def extract(source_path: str) -> pd.DataFrame:
    """Extract data from CSV."""
    logger.info("Extracting from %s", source_path)
    return pd.read_csv(source_path, parse_dates=['created_at'])

def transform(df: pd.DataFrame) -> pd.DataFrame:
    """Clean and transform data."""
    logger.info("Transforming %d rows", len(df))
    df = df.dropna(subset=['email'])
    df = df.drop_duplicates(subset=['user_id'])
    df['email'] = df['email'].str.lower()
    df['country'] = df['country'].fillna('UNKNOWN')
    return df

def load(df: pd.DataFrame, table: str, engine):
    """Load to database."""
    logger.info("Loading %d rows to %s", len(df), table)
    df.to_sql(table, engine, if_exists='replace', index=False)
```

---

## Polars (Faster)

```python
import polars as pl

df = pl.scan_parquet("data/*.parquet")  # Lazy

result = (
    df.filter(pl.col("amount") > 0)
    .group_by("category")
    .agg([
        pl.count().alias("total"),
        pl.col("amount").sum().alias("revenue"),
    ])
    .sort("revenue", descending=True)
    .collect()  # Ejecutar
)
```

---

## Pandas vs Polars

| Feature | Pandas | Polars |
|---------|--------|--------|
| Speed | 1x | 5-50x |
| Memory | Alto | Bajo |
| Lazy eval | ❌ | ✅ |
| Multi-thread | ❌ | ✅ |
| API | Familiar | Similar |

---

## Conceptos Relacionados

- [[Apache Spark Fundamentals]] - Big data
- [[Data Pipeline Patterns]] - Patterns
- [[Data Quality and Testing]] - Testing
- [[Generator Pipelines]] - Memory efficient

---

*"Polars is the modern pandas."*
