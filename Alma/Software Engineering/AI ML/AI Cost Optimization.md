# AI Cost Optimization 💰

> Optimizar costos de LLMs y AI en producción.

---

## Estrategias

| Estrategia | Ahorro |
|-----------|--------|
| Caching responses | 80%+ |
| Smaller models (GPT-4o-mini) | 90%+ |
| Batching requests | 50%+ |
| Prompt optimization (shorter) | 30-50% |
| Fine-tuning (less tokens) | 50%+ |
| Local models (Ollama) | 100% (hardware only) |

---

## Semantic Cache

```python
import hashlib

class SemanticCache:
    def __init__(self, embeddings, vectorstore, threshold=0.95):
        self.embeddings = embeddings
        self.vectorstore = vectorstore
        self.threshold = threshold
    
    def get(self, query):
        results = self.vectorstore.similarity_search_with_score(query, k=1)
        if results and results[0][1] >= self.threshold:
            return results[0][0].metadata['response']
        return None
    
    def set(self, query, response):
        self.vectorstore.add_texts([query], metadatas=[{"response": response}])
```

---

## Local Models

```bash
# Ollama
ollama pull llama3.1
ollama run llama3.1 "Explain microservices"

# Python
from ollama import chat
response = chat('llama3.1', messages=[{'role': 'user', 'content': 'Hello'}])
```

---

## Conceptos Relacionados

- [[LLM Fundamentals]] - LLMs
- [[RAG Architecture]] - RAG
- [[ML Model Serving]] - Serving

---

*"The cheapest API call is the one you don't make."*
