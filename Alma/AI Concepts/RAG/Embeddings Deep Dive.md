# Embeddings Deep Dive 🔢

> Representación vectorial de texto para búsqueda semántica.

---

## Conceptos

```
┌─────────────────────────────────────────────────────────────────┐
│                         Embeddings                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  "Python is great"  →  [0.12, -0.34, 0.56, ...]  (1536 dims)   │
│                                     ↓                            │
│                        Espacio Vectorial                         │
│                                                                  │
│          "programming"              "cooking"                    │
│               •                         •                        │
│           "Python"                  "recipe"                     │
│               •                         •                        │
│           "code"             (lejos)    "food"                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## OpenAI Embeddings

```python
# openai_embeddings.py
"""Embeddings con OpenAI."""
from openai import OpenAI
from typing import List
import numpy as np

client = OpenAI()


def get_embedding(text: str, model: str = "text-embedding-3-small") -> List[float]:
    """Genera embedding para un texto."""
    response = client.embeddings.create(
        model=model,
        input=text,
        dimensions=1536  # Opcional, reduce dimensiones
    )
    return response.data[0].embedding


def get_embeddings_batch(texts: List[str]) -> List[List[float]]:
    """Embeddings en batch (más eficiente)."""
    response = client.embeddings.create(
        model="text-embedding-3-small",
        input=texts
    )
    return [d.embedding for d in response.data]


# Similaridad coseno
def cosine_similarity(a: List[float], b: List[float]) -> float:
    a = np.array(a)
    b = np.array(b)
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))


# Uso
emb1 = get_embedding("Python programming")
emb2 = get_embedding("Software development")
emb3 = get_embedding("Cooking recipes")

print(f"Python vs Software: {cosine_similarity(emb1, emb2):.3f}")  # ~0.85
print(f"Python vs Cooking: {cosine_similarity(emb1, emb3):.3f}")   # ~0.25
```

---

## Sentence Transformers (Local)

```python
# local_embeddings.py
"""Embeddings locales con Sentence Transformers."""
from sentence_transformers import SentenceTransformer


# Cargar modelo
model = SentenceTransformer("all-MiniLM-L6-v2")  # 384 dims, rápido
# model = SentenceTransformer("all-mpnet-base-v2")  # 768 dims, mejor

# Generar embeddings
texts = [
    "Python programming language",
    "JavaScript web development",
    "Machine learning with Python"
]

embeddings = model.encode(texts)

# Búsqueda semántica
query = model.encode("programming in Python")
similarities = model.similarity(query.reshape(1, -1), embeddings)
print(similarities)  # Scores de similitud
```

---

## Google Gemini Embeddings

```python
# gemini_embeddings.py
"""Embeddings con Google Gemini."""
import google.generativeai as genai

genai.configure(api_key=os.getenv("GOOGLE_API_KEY"))


def get_gemini_embedding(text: str) -> List[float]:
    """Embedding con Gemini."""
    result = genai.embed_content(
        model="models/embedding-001",
        content=text,
        task_type="retrieval_document"  # o "retrieval_query"
    )
    return result["embedding"]
```

---

## Comparación de Modelos

| Modelo | Dims | Contexto | Costo | Uso |
|--------|------|----------|-------|-----|
| `text-embedding-3-small` | 1536 | 8191 | $0.02/1M | General |
| `text-embedding-3-large` | 3072 | 8191 | $0.13/1M | Alta precisión |
| `all-MiniLM-L6-v2` | 384 | 256 | Gratis | Local, rápido |
| `all-mpnet-base-v2` | 768 | 384 | Gratis | Local, mejor |

---

## Best Practices

| Practice | Descripción |
|----------|-------------|
| **Batch processing** | Procesar múltiples textos a la vez |
| **Caching** | Guardar embeddings, son determinísticos |
| **Normalización** | Normalizar antes de similitud |
| **Task type** | Usar tipo correcto (query vs doc) |

---

## Conceptos Relacionados

- [[Chunking Strategies]] - Preparar texto
- [[Vector Databases]] - Almacenar embeddings
- [[RAG - Retrieval Augmented Generation]] - Pipeline completo
- [[AI Concepts]] - Índice principal

---

*"Embeddings turn words into numbers that capture meaning."*
