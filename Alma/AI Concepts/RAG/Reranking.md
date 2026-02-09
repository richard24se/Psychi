# Reranking 🏆

> Reordenar resultados para mejor relevancia.

---

## Por Qué Reranking

```
┌─────────────────────────────────────────────────────────────────┐
│                    Two-Stage Retrieval                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Query ──→ Fast Retrieval ──→ Reranker ──→ Top Results         │
│              (Vector DB)       (Cross-Encoder)                  │
│              1000 docs         50 docs → 10 best                │
│                                                                  │
│  Stage 1: Fast but less precise (bi-encoder)                   │
│  Stage 2: Slow but precise (cross-encoder)                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Cross-Encoder

```python
from sentence_transformers import CrossEncoder


reranker = CrossEncoder('cross-encoder/ms-marco-MiniLM-L-6-v2')


def rerank(query: str, documents: list, top_k: int = 10) -> list:
    """Rerank documents usando cross-encoder."""
    # Crear pares query-document
    pairs = [[query, doc] for doc in documents]
    
    # Score con cross-encoder
    scores = reranker.predict(pairs)
    
    # Ordenar por score
    ranked = sorted(zip(documents, scores), key=lambda x: x[1], reverse=True)
    
    return [doc for doc, score in ranked[:top_k]]


# Uso
initial_results = vector_db.search(query, k=100)
final_results = rerank(query, initial_results, top_k=10)
```

---

## Cohere Rerank API

```python
import cohere


co = cohere.Client(api_key)


def cohere_rerank(query: str, documents: list, top_n: int = 10):
    response = co.rerank(
        model="rerank-english-v2.0",
        query=query,
        documents=documents,
        top_n=top_n
    )
    
    return [documents[r.index] for r in response.results]
```

---

## Conceptos Relacionados

- [[Hybrid Search]] - Búsqueda combinada
- [[RAG - Retrieval Augmented Generation]] - Pipeline
- [[Embeddings Deep Dive]] - Embeddings
- [[AI Concepts]] - Índice

---

*"Find the best after finding many."*
