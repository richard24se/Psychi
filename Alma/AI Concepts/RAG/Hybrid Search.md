# Hybrid Search 🔍

> Combinar búsqueda semántica y keyword.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                      Hybrid Search                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Query ─┬─→ Semantic Search (Vector) ──┐                        │
│         │                              ├──→ Fusion ──→ Results  │
│         └─→ Keyword Search (BM25) ─────┘                        │
│                                                                  │
│  Mejor de ambos mundos:                                         │
│  • Semántica: entiende significado                              │
│  • Keyword: encuentra términos exactos                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Implementación

```python
from rank_bm25 import BM25Okapi
import numpy as np


class HybridSearch:
    def __init__(self, documents: list, embeddings_model, alpha: float = 0.5):
        self.documents = documents
        self.alpha = alpha  # Balance semantic/keyword
        
        # BM25 para keyword
        tokenized = [doc.split() for doc in documents]
        self.bm25 = BM25Okapi(tokenized)
        
        # Embeddings para semantic
        self.embeddings = embeddings_model.encode(documents)
    
    def search(self, query: str, top_k: int = 10) -> list:
        # Keyword scores
        keyword_scores = self.bm25.get_scores(query.split())
        keyword_scores = keyword_scores / keyword_scores.max()
        
        # Semantic scores
        query_embedding = self.embeddings_model.encode(query)
        semantic_scores = np.dot(self.embeddings, query_embedding)
        semantic_scores = (semantic_scores - semantic_scores.min()) / (semantic_scores.max() - semantic_scores.min())
        
        # Fusion
        combined = self.alpha * semantic_scores + (1 - self.alpha) * keyword_scores
        
        # Top results
        top_indices = np.argsort(combined)[::-1][:top_k]
        return [self.documents[i] for i in top_indices]
```

---

## Reciprocal Rank Fusion

```python
def reciprocal_rank_fusion(rankings: list, k: int = 60) -> list:
    """RRF para combinar rankings."""
    scores = {}
    
    for ranking in rankings:
        for rank, doc in enumerate(ranking):
            if doc not in scores:
                scores[doc] = 0
            scores[doc] += 1 / (k + rank + 1)
    
    return sorted(scores.keys(), key=lambda x: scores[x], reverse=True)
```

---

## Conceptos Relacionados

- [[RAG - Retrieval Augmented Generation]] - RAG
- [[Vector Databases]] - Semantic
- [[Reranking]] - Post-processing
- [[AI Concepts]] - Índice

---

*"Best of both search worlds."*
