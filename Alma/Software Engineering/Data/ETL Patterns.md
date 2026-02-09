# ETL Patterns 🔄

> Extract, Transform, Load para data pipelines.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                         ETL Pipeline                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Sources          Transform           Destinations              │
│  ──────           ─────────           ────────────              │
│  [Database] ───→  • Clean            ───→ [Data Warehouse]      │
│  [API]      ───→  • Aggregate        ───→ [Data Lake]           │
│  [Files]    ───→  • Enrich           ───→ [Analytics DB]        │
│                   • Validate                                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Python ETL

```python
from abc import ABC, abstractmethod
from typing import Iterator
import logging

logger = logging.getLogger(__name__)


class Extractor(ABC):
    @abstractmethod
    def extract(self) -> Iterator[dict]: ...


class Transformer(ABC):
    @abstractmethod
    def transform(self, record: dict) -> dict: ...


class Loader(ABC):
    @abstractmethod
    def load(self, records: Iterator[dict]) -> int: ...


class DatabaseExtractor(Extractor):
    def __init__(self, connection):
        self.conn = connection
    
    def extract(self) -> Iterator[dict]:
        cursor = self.conn.execute("SELECT * FROM users")
        for row in cursor:
            yield dict(row)


class CleanTransformer(Transformer):
    def transform(self, record: dict) -> dict:
        return {
            "name": record["name"].strip().title(),
            "email": record["email"].lower(),
            "created_at": record["created_at"].isoformat()
        }


class ETLPipeline:
    def __init__(self, extractor, transformers, loader):
        self.extractor = extractor
        self.transformers = transformers
        self.loader = loader
    
    def run(self) -> int:
        def process():
            for record in self.extractor.extract():
                for transformer in self.transformers:
                    record = transformer.transform(record)
                yield record
        
        return self.loader.load(process())
```

---

## ELT vs ETL

| ETL | ELT |
|-----|-----|
| Transform before load | Transform after load |
| Limited storage | Cheap storage (cloud) |
| Structured data | All data types |

---

## Conceptos Relacionados

- [[Apache Airflow]] - Orquestación
- [[Apache Kafka]] - Streaming
- [[Data Quality]] - Validación
- [[Software Engineering]] - Índice

---

*"Move data with purpose."*
