# Chunking Strategies ✂️

> Dividir documentos para RAG y procesamiento LLM.

---

## ¿Por Qué es Importante el Chunking?

El chunking es **crítico** para RAG porque:

| Beneficio | Descripción |
|-----------|-------------|
| **Precisión en retrieval** | Chunks focalizados = mejor match semántico |
| **Context window** | LLMs tienen límites de tokens (8K-128K) |
| **Reducción de ruido** | Menos contenido irrelevante en el prompt |
| **Costo eficiente** | Menos tokens = menor costo de API |
| **Coherencia** | Preservar ideas completas para respuestas coherentes |

> [!WARNING]
> Chunks muy pequeños pierden contexto. Chunks muy grandes introducen ruido y aumentan costos.

---

## Estrategias

```
┌─────────────────────────────────────────────────────────────────┐
│                    Chunking Strategies                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Fixed Size    │  Sentence     │  Semantic     │  Recursive     │
│  ───────────   │  ─────────    │  ─────────    │  ──────────    │
│  500 tokens    │  Por oración  │  Por tópico   │  Jerárquico    │
│  50% overlap   │  Natural      │  Embeddings   │  Fallback      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Fixed Size Chunking

**Cuándo usar:** Documentos homogéneos, logs, datos tabulares.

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
        
        start = end - overlap  # Overlap para contexto
    
    return chunks


# Uso
text = "Long document text..."
chunks = chunk_by_tokens(text, chunk_size=500, overlap=50)
```

---

## Sentence-Based Chunking

**Cuándo usar:** Narrativas, noticias, blogs, contenido editorial.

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

**Cuándo usar:** Documentos largos multi-tema, papers, manuales.

```python
# semantic_chunking.py
"""Chunking semántico con embeddings."""
from sentence_transformers import SentenceTransformer
import numpy as np
from typing import List
import nltk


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

**Cuándo usar:** Código fuente, documentación técnica, markdown.

```python
# recursive_chunking.py
"""Chunking recursivo jerárquico."""
from langchain.text_splitter import RecursiveCharacterTextSplitter


splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    separators=["\n\n", "\n", ". ", " ", ""],  # Jerarquía de fallback
    length_function=len
)

chunks = splitter.split_text(text)
```

---

## Estrategias Avanzadas

### Parent-Child Chunking

Indexa chunks pequeños pero recupera el chunk padre para más contexto.

```python
# parent_child_chunking.py
"""Parent-child para mejor contexto."""
from typing import List, Dict


def create_parent_child_chunks(
    text: str,
    parent_size: int = 2000,
    child_size: int = 400
) -> List[Dict]:
    """Crea relación parent-child entre chunks."""
    # 1. Crear chunks padres
    parents = chunk_by_tokens(text, chunk_size=parent_size, overlap=0)
    
    result = []
    for i, parent in enumerate(parents):
        # 2. Crear hijos de cada padre
        children = chunk_by_tokens(parent, chunk_size=child_size, overlap=50)
        
        for j, child in enumerate(children):
            result.append({
                "id": f"parent_{i}_child_{j}",
                "parent_id": f"parent_{i}",
                "content": child,           # Se indexa el hijo
                "parent_content": parent    # Se retorna el padre
            })
    
    return result


# Al buscar: indexas 'content', pero retornas 'parent_content'
```

### Agentic Chunking (LLM-based)

Usa un LLM para decidir dónde cortar.

```python
# agentic_chunking.py
"""Chunking con LLM para decisiones."""
from openai import OpenAI

client = OpenAI()


def llm_chunk(text: str, max_chunks: int = 10) -> List[str]:
    """Usa LLM para chunking inteligente."""
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {
                "role": "system",
                "content": """Divide el texto en chunks coherentes.
                Cada chunk debe contener UNA idea o tema completo.
                Retorna JSON: {"chunks": ["chunk1", "chunk2", ...]}"""
            },
            {"role": "user", "content": text}
        ],
        response_format={"type": "json_object"}
    )
    
    return json.loads(response.choices[0].message.content)["chunks"]
```

---

## Casos de Uso por Industria

| Industria | Documento | Estrategia | Chunk Size |
|-----------|-----------|------------|------------|
| **Legal** | Contratos | Recursive + cláusulas | 800-1200 |
| **Médico** | Papers | Semantic por sección | 500-800 |
| **E-commerce** | Reviews | Sentence-based | 300-500 |
| **Finanzas** | Reportes | Parent-child | Parent: 2K, Child: 400 |
| **Tech** | Código | Recursive con separadores | 500-1000 |
| **Soporte** | FAQs | Pregunta-respuesta par | 200-400 |

---

## Parámetros Recomendados

```python
# config.py
"""Configuración recomendada por caso."""

CHUNK_CONFIGS = {
    "general": {
        "size": 500,
        "overlap": 50,
        "strategy": "recursive"
    },
    "qa_bot": {
        "size": 400,
        "overlap": 100,
        "strategy": "sentence"
    },
    "code_search": {
        "size": 1000,
        "overlap": 200,
        "strategy": "recursive",
        "separators": ["\nclass ", "\ndef ", "\n\n", "\n"]
    },
    "legal_docs": {
        "size": 800,
        "overlap": 150,
        "strategy": "recursive",
        "separators": ["\n\nArticle", "\n\nSection", "\n\n", "\n"]
    }
}
```

---

## Métricas para Evaluar Chunking

```python
# evaluate_chunks.py
"""Evalúa calidad del chunking."""

def chunk_metrics(chunks: List[str]) -> Dict:
    """Calcula métricas de calidad."""
    sizes = [len(c.split()) for c in chunks]
    
    return {
        "total_chunks": len(chunks),
        "avg_size": sum(sizes) / len(sizes),
        "min_size": min(sizes),
        "max_size": max(sizes),
        "std_dev": np.std(sizes),
        "size_variance": max(sizes) / min(sizes) if min(sizes) > 0 else 0
    }


# Objetivo: variance < 2, std_dev baja
```

---

## Comparación

| Estrategia | Pros | Contras | Uso |
|------------|------|---------|-----|
| **Fixed** | Simple, predecible | Corta ideas | General |
| **Sentence** | Preserva ideas | Tamaño variable | Narrativos |
| **Semantic** | Coherencia temática | Costoso | Documentos largos |
| **Recursive** | Flexible | Configuración | Código, docs |
| **Parent-Child** | Mejor contexto | Complejidad | Docs técnicos |
| **Agentic** | Máxima calidad | Costoso, lento | Docs críticos |

---

## Anti-Patterns ❌

| Error | Por qué es malo | Solución |
|-------|-----------------|----------|
| Chunks muy pequeños (<100 tokens) | Pierde contexto | Aumentar size |
| Sin overlap | Corta ideas a la mitad | 10-20% overlap |
| Ignorar estructura | Headers/secciones rotas | Recursive con separadores |
| Un solo tamaño para todo | Subóptimo | Config por tipo de doc |

---

## Conceptos Relacionados

- [[RAG - Retrieval Augmented Generation]] - Pipeline completo
- [[Embeddings Deep Dive]] - Generación de vectores
- [[Vector Databases]] - Almacenamiento
- [[Semantic Search]] - Búsqueda semántica
- [[AI Concepts]] - Índice principal

---

*"Good chunking is the foundation of good RAG."*
