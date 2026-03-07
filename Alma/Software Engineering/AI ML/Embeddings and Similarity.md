# Embeddings and Similarity 🧮

> Vectores de embeddings para búsqueda semántica y similarity.

---

## OpenAI Embeddings

```python
from openai import OpenAI

client = OpenAI()

response = client.embeddings.create(
    model="text-embedding-3-small",
    input=["Python is a programming language", "Java is compiled"],
)

embedding = response.data[0].embedding  # Vector de 1536 dims
```

---

## Similarity Metrics

| Métrica | Rango | Uso |
|---------|-------|-----|
| **Cosine** | -1 to 1 | Texto (más común) |
| **Euclidean** | 0 to ∞ | Spatial data |
| **Dot Product** | -∞ to ∞ | Normalized vectors |

```python
import numpy as np

def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))
```

---

## Sentence Transformers

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer('all-MiniLM-L6-v2')
embeddings = model.encode(["Hello World", "Hola Mundo"])
similarity = cosine_similarity(embeddings[0], embeddings[1])
```

---

## Conceptos Relacionados

- [[RAG Architecture]] - RAG
- [[Vector Databases]] - Vector DBs
- [[LLM Fundamentals]] - Embeddings

---

*"Embeddings: meaning as numbers."*
