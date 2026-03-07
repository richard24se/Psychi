# Data Governance 📋

> Gobernanza de datos: catálogo, lineage, y compliance.

---

## Data Catalog

| Herramienta | Tipo |
|------------|------|
| **DataHub** | Open source (LinkedIn) |
| **OpenMetadata** | Open source |
| **Atlan** | Commercial |
| **GCP Data Catalog** | GCP native |
| **AWS Glue Catalog** | AWS native |

---

## Data Lineage

```
Source DB → Extract (Airflow) → Bronze (S3) → Transform (dbt) → Gold (BigQuery) → Dashboard
```

---

## Metadata Management

```python
# OpenMetadata Python SDK
from metadata.ingestion.api.workflow import Workflow

config = {
    "source": {
        "type": "postgres",
        "config": {
            "host_port": "localhost:5432",
            "database": "myapp",
        }
    },
    "sink": {
        "type": "metadata-rest",
        "config": {"api_endpoint": "http://openmetadata:8585/api"}
    }
}

workflow = Workflow.create(config)
workflow.execute()
```

---

## Principios

| Principio | Descripción |
|-----------|-------------|
| **Ownership** | Cada dataset tiene un dueño |
| **Discovery** | Fácil encontrar datos |
| **Quality** | Métricas de calidad automatizadas |
| **Compliance** | GDPR, CCPA, SOX |
| **Lineage** | Trazabilidad end-to-end |

---

## Conceptos Relacionados

- [[Data Quality and Testing]] - Data quality
- [[dbt Data Transformation]] - dbt docs
- [[Data Lake Architecture]] - Data Lake

---

*"Know your data, own your data."*
