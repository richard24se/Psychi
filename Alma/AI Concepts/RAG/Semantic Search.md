# Semantic Search 🔎

> Búsqueda por significado, no keywords.

---

## Concepto

```
┌─────────────────────────────────────────────────────────────────┐
│              Keyword vs Semantic Search                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Keyword:                                                       │
│  "car" → docs con "car"                                         │
│  No encuentra "automobile", "vehicle"                           │
│                                                                  │
│  Semantic:                                                      │
│  "car" → docs sobre vehículos                                   │
│  Encuentra "automobile", "vehicle", "transportation"            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Pipeline

```python
from sentence_transformers import SentenceTransformer
import chromadb


# 1. Modelo de embeddings
model = SentenceTransformer("all-MiniLM-L6-v2")

# 2. Vector store
client = chromadb.Client()
collection = client.create_collection("documents")


# 3. Indexar documentos
def index_documents(documents: list[str]):
    embeddings = model.encode(documents)
    
    collection.add(
        documents=documents,
        embeddings=embeddings.tolist(),
        ids=[f"doc_{i}" for i in range(len(documents))]
    )


# 4. Buscar
def search(query: str, k: int = 5) -> list[str]:
    query_embedding = model.encode([query])
    
    results = collection.query(
        query_embeddings=query_embedding.tolist(),
        n_results=k
    )
    
    return results["documents"][0]
```

---

## Con OpenAI

```python
import openai


def get_embedding(text: str) -> list[float]:
    response = openai.embeddings.create(
        model="text-embedding-3-small",
        input=text
    )
    return response.data[0].embedding
```

---

## vs Keyword

| Keyword | Semantic |
|---------|----------|
| Fast | Slower |
| Exact match | Similar meaning |
| BM25, TF-IDF | Embeddings |

---

## Conceptos Relacionados

- [[Embeddings Deep Dive]] - Embeddings
- [[Vector Databases]] - Storage
- [[RAG - Retrieval Augmented Generation]] - RAG
- [[AI Concepts]] - Índice

---

*"Search by meaning, not words."*
