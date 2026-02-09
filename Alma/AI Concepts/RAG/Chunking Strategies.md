# Chunking Strategies ✂️

> Dividir documentos para RAG y procesamiento LLM.

---

## Estrategias

```
┌─────────────────────────────────────────────────────────────────┐
│                    Chunking Strategies                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Fixed Size    │  Sentence     │  Semantic     │  Recursive     │
│  ───────────   │  ─────────    │  ─────────    │  ──────────    │
│  500 tokens    │  Por oración  │  Por tópico   │  Jerárquico    │
│  50% overlap   │  Natural      │  Embeddings   │  Fallback      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Fixed Size Chunking

```python
# fixed_chunking.py
"""Chunking por tamaño fijo."""
import tiktoken
from typing import List


def chunk_by_tokens(
    text: str,
    chunk_size: int = 500,
    overlap: int = 50,
    model: str = "gpt-4o"
) -> List[str]:
    """Divide texto en chunks de N tokens con overlap."""
    encoding = tiktoken.encoding_for_model(model)
    tokens = encoding.encode(text)
    
    chunks = []
    start = 0
    
    while start < len(tokens):
        end = start + chunk_size
        chunk_tokens = tokens[start:end]
        chunk_text = encoding.decode(chunk_tokens)
        chunks.append(chunk_text)
        
        start = end - overlap  # Overlap
    
    return chunks


# Uso
text = "Long document text..."
chunks = chunk_by_tokens(text, chunk_size=500, overlap=50)
```

---

## Sentence-Based Chunking

```python
# sentence_chunking.py
"""Chunking por oraciones."""
import nltk
from typing import List

nltk.download("punkt")


def chunk_by_sentences(
    text: str,
    max_sentences: int = 5,
    overlap_sentences: int = 1
) -> List[str]:
    """Divide por grupos de oraciones."""
    sentences = nltk.sent_tokenize(text)
    
    chunks = []
    start = 0
    
    while start < len(sentences):
        end = min(start + max_sentences, len(sentences))
        chunk = " ".join(sentences[start:end])
        chunks.append(chunk)
        
        start = end - overlap_sentences
    
    return chunks
```

---

## Semantic Chunking

```python
# semantic_chunking.py
"""Chunking semántico con embeddings."""
from sentence_transformers import SentenceTransformer
import numpy as np
from typing import List


def semantic_chunk(
    text: str,
    similarity_threshold: float = 0.75
) -> List[str]:
    """Divide cuando cambia el tópico semántico."""
    model = SentenceTransformer("all-MiniLM-L6-v2")
    
    sentences = nltk.sent_tokenize(text)
    embeddings = model.encode(sentences)
    
    chunks = []
    current_chunk = [sentences[0]]
    
    for i in range(1, len(sentences)):
        # Cosine similarity con oración anterior
        sim = np.dot(embeddings[i], embeddings[i-1]) / (
            np.linalg.norm(embeddings[i]) * np.linalg.norm(embeddings[i-1])
        )
        
        if sim < similarity_threshold:
            # Nuevo chunk por cambio de tópico
            chunks.append(" ".join(current_chunk))
            current_chunk = [sentences[i]]
        else:
            current_chunk.append(sentences[i])
    
    if current_chunk:
        chunks.append(" ".join(current_chunk))
    
    return chunks
```

---

## Recursive Chunking

```python
# recursive_chunking.py
"""Chunking recursivo jerárquico."""
from langchain.text_splitter import RecursiveCharacterTextSplitter


splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    separators=["\n\n", "\n", ". ", " ", ""],  # Jerarquía
    length_function=len
)

chunks = splitter.split_text(text)
```

---

## Comparación

| Estrategia | Pros | Contras | Uso |
|------------|------|---------|-----|
| **Fixed** | Simple, predecible | Corta ideas | General |
| **Sentence** | Preserva ideas | Tamaño variable | Narrativos |
| **Semantic** | Coherencia temática | Costoso | Documentos largos |
| **Recursive** | Flexible | Configuración | Código, docs |

---

## Conceptos Relacionados

- [[RAG - Retrieval Augmented Generation]] - Pipeline completo
- [[Embeddings Deep Dive]] - Generación de vectores
- [[Vector Databases]] - Almacenamiento
- [[AI Concepts]] - Índice principal

---

*"Good chunking is the foundation of good RAG."*
