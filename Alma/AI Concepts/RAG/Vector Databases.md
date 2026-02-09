# Vector Databases 🗄️

> Bases de datos optimizadas para búsqueda por similitud.

---

## Contenido

1. [Conceptos](#conceptos)
2. [Comparación](#comparación)
3. [ChromaDB](#chromadb)
4. [Pinecone](#pinecone)
5. [Best Practices](#best-practices)

---

## Conceptos

### ¿Qué es un Vector Database?

```
┌─────────────────────────────────────────────────────┐
│                  Vector Database                    │
├─────────────────────────────────────────────────────┤
│                                                      │
│  Texto → Embedding Model → Vector [0.12, -0.34...] │
│                                     ↓                │
│                              ┌──────────────┐       │
│                              │   Indexing   │       │
│                              │  (HNSW/IVF)  │       │
│                              └──────────────┘       │
│                                     ↓                │
│  Query → Embedding → Vector → Similarity Search    │
│                                     ↓                │
│                              Top-K Results          │
│                                                      │
└─────────────────────────────────────────────────────┘
```

### Algoritmos de Indexación

| Algoritmo | Descripción | Uso |
|-----------|-------------|-----|
| **HNSW** | Hierarchical Navigable Small World | Mejor calidad, más memoria |
| **IVF** | Inverted File Index | Balance calidad/velocidad |
| **LSH** | Locality Sensitive Hashing | Muy rápido, menos preciso |

---

## Comparación

| Feature | ChromaDB | Pinecone | Weaviate |
|---------|----------|----------|----------|
| **Hosting** | Self-hosted | Cloud | Ambos |
| **Precio** | Gratis | Pago | Freemium |
| **Escalabilidad** | Limitada | Alta | Alta |
| **Setup** | Simple | Simple | Medio |
| **Uso** | Desarrollo | Producción | Producción |

---

## ChromaDB

```python
# chromadb_example.py
"""Uso de ChromaDB."""
import chromadb
from chromadb.utils import embedding_functions
import logging

logger = logging.getLogger(__name__)


# Cliente
client = chromadb.Client()  # En memoria
# client = chromadb.PersistentClient(path="./chroma_db")  # Persistente


# Función de embedding
openai_ef = embedding_functions.OpenAIEmbeddingFunction(
    api_key="your-key",
    model_name="text-embedding-3-small"
)


# Crear colección
collection = client.get_or_create_collection(
    name="documents",
    embedding_function=openai_ef,
    metadata={"hnsw:space": "cosine"}
)


# Agregar documentos
collection.add(
    documents=[
        "Python es un lenguaje de programación",
        "FastAPI es un framework web async",
        "Redis es una base de datos en memoria"
    ],
    ids=["doc1", "doc2", "doc3"],
    metadatas=[
        {"category": "lenguaje"},
        {"category": "framework"},
        {"category": "database"}
    ]
)


# Buscar
results = collection.query(
    query_texts=["¿Cómo crear APIs rápidas?"],
    n_results=2,
    where={"category": "framework"}  # Filtro opcional
)

for doc, score in zip(results["documents"][0], results["distances"][0]):
    print(f"Score: {score:.3f} - {doc}")
```

---

## Pinecone

```python
# pinecone_example.py
"""Uso de Pinecone."""
from pinecone import Pinecone, ServerlessSpec
import logging

logger = logging.getLogger(__name__)


# Inicializar
pc = Pinecone(api_key="your-api-key")


# Crear índice
pc.create_index(
    name="documents",
    dimension=1536,
    metric="cosine",
    spec=ServerlessSpec(cloud="aws", region="us-east-1")
)


# Conectar
index = pc.Index("documents")


# Upsert
index.upsert(vectors=[
    {
        "id": "doc1",
        "values": [0.1, 0.2, ...],  # Vector de 1536 dims
        "metadata": {"category": "framework", "text": "FastAPI es..."}
    }
])


# Query
results = index.query(
    vector=[0.1, 0.2, ...],
    top_k=5,
    include_metadata=True,
    filter={"category": {"$eq": "framework"}}
)

for match in results["matches"]:
    print(f"Score: {match['score']:.3f} - {match['metadata']['text']}")
```

---

## Best Practices

| Practice | Descripción |
|----------|-------------|
| **Chunk size** | 256-512 tokens óptimo |
| **Metadata** | Agregar para filtrado eficiente |
| **Batch upserts** | Más eficiente que uno a uno |
| **Índices híbridos** | Combinar semántico + keyword |
| **Monitoring** | Métricas de latencia y recall |

---

## Conceptos Relacionados

- [[RAG - Retrieval Augmented Generation]] - Usando vector DBs
- [[Embeddings Deep Dive]] - Generación de vectores
- [[Redis Caching]] - Caching de resultados
- [[AI Concepts]] - Índice principal

---

*"Vector databases make semantic search possible at scale."*
