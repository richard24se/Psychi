# Elasticsearch Deep Dive 🔍

> Full-text search y analytics con Elasticsearch.

---

## Índices y Mappings

```json
PUT /products
{
  "mappings": {
    "properties": {
      "name": {"type": "text", "analyzer": "standard"},
      "description": {"type": "text"},
      "price": {"type": "float"},
      "category": {"type": "keyword"},
      "created_at": {"type": "date"},
      "tags": {"type": "keyword"}
    }
  }
}
```

---

## Python Client

```python
from elasticsearch import Elasticsearch

es = Elasticsearch(['http://localhost:9200'])

# Index document
es.index(index='products', id=1, document={
    'name': 'Python Book', 'price': 29.99, 'category': 'books'
})

# Search
results = es.search(index='products', query={
    'bool': {
        'must': [{'match': {'name': 'python'}}],
        'filter': [{'range': {'price': {'lte': 50}}}]
    }
})

# Aggregation
agg_results = es.search(index='products', aggs={
    'by_category': {
        'terms': {'field': 'category'},
        'aggs': {'avg_price': {'avg': {'field': 'price'}}}
    }
})
```

---

## Conceptos Relacionados

- [[ELK Stack]] - ELK
- [[PostgreSQL Advanced]] - Alternativa SQL
- [[Redis Data Structures]] - Cache

---

*"Elasticsearch: search everything, fast."*
