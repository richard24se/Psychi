# RAG - Retrieval Augmented Generation 📚

> Potenciando LLMs con conocimiento externo en tiempo real.

---

## Contenido

1. [Arquitectura](#arquitectura)
2. [Pipeline de Ingesta](#pipeline-de-ingesta)
3. [Retrieval](#retrieval)
4. [Generación](#generación)
5. [Optimizaciones](#optimizaciones)

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                        RAG Pipeline                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  INGESTA                                                         │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐     │
│  │Documents │ → │ Chunking │ → │Embedding │ → │Vector DB │     │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘     │
│                                                                  │
│  RETRIEVAL + GENERATION                                          │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐     │
│  │  Query   │ → │Embedding │ → │ Search   │ → │   LLM    │     │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘     │
│                                      ↓                           │
│                               Retrieved Docs                     │
│                                      ↓                           │
│                              ┌──────────────┐                    │
│                              │   Response   │                    │
│                              └──────────────┘                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Pipeline de Ingesta

### Chunking

```python
# chunking.py
"""Estrategias de chunking."""
from typing import List
import logging

logger = logging.getLogger(__name__)


def chunk_by_tokens(text: str, chunk_size: int = 512, overlap: int = 50) -> List[str]:
    """
    Chunking por tokens con overlap.
    
    Args:
        text: Texto a dividir.
        chunk_size: Tokens por chunk.
        overlap: Tokens de overlap.
    """
    import tiktoken
    
    enc = tiktoken.encoding_for_model("gpt-4")
    tokens = enc.encode(text)
    
    chunks = []
    start = 0
    
    while start < len(tokens):
        end = start + chunk_size
        chunk_tokens = tokens[start:end]
        chunk_text = enc.decode(chunk_tokens)
        chunks.append(chunk_text)
        start = end - overlap
    
    logger.info(f"Created {len(chunks)} chunks")
    return chunks


def chunk_by_sentences(text: str, max_sentences: int = 5) -> List[str]:
    """Chunking semántico por oraciones."""
    import nltk
    
    sentences = nltk.sent_tokenize(text)
    chunks = []
    
    for i in range(0, len(sentences), max_sentences):
        chunk = " ".join(sentences[i:i + max_sentences])
        chunks.append(chunk)
    
    return chunks
```

### Embeddings

```python
# embeddings.py
"""Generación de embeddings."""
import numpy as np
from typing import List
import logging

logger = logging.getLogger(__name__)


class EmbeddingService:
    """Servicio de embeddings."""
    
    def __init__(self, model: str = "text-embedding-3-small"):
        self.model = model
        self.client = self._get_client()
    
    def embed(self, text: str) -> List[float]:
        """Genera embedding para un texto."""
        response = self.client.embeddings.create(
            model=self.model,
            input=text
        )
        return response.data[0].embedding
    
    def embed_batch(self, texts: List[str]) -> List[List[float]]:
        """Embeddings en batch."""
        response = self.client.embeddings.create(
            model=self.model,
            input=texts
        )
        return [d.embedding for d in response.data]
```

### Vector Store

```python
# vector_store.py
"""Almacenamiento vectorial."""
import chromadb
from typing import List, Dict
import logging

logger = logging.getLogger(__name__)


class VectorStore:
    """Wrapper para ChromaDB."""
    
    def __init__(self, collection_name: str = "documents"):
        self.client = chromadb.Client()
        self.collection = self.client.get_or_create_collection(
            name=collection_name,
            metadata={"hnsw:space": "cosine"}
        )
    
    def add(self, documents: List[str], embeddings: List[List[float]], 
            ids: List[str], metadatas: List[Dict] = None):
        """Agrega documentos."""
        self.collection.add(
            documents=documents,
            embeddings=embeddings,
            ids=ids,
            metadatas=metadatas
        )
        logger.info(f"Added {len(documents)} documents")
    
    def search(self, query_embedding: List[float], n_results: int = 5) -> Dict:
        """Busca documentos similares."""
        results = self.collection.query(
            query_embeddings=[query_embedding],
            n_results=n_results
        )
        return results
```

---

## Retrieval

```python
# retrieval.py
"""Retrieval con reranking."""
from typing import List, Dict
import logging

logger = logging.getLogger(__name__)


class Retriever:
    """Retriever con múltiples estrategias."""
    
    def __init__(self, vector_store, embedding_service):
        self.store = vector_store
        self.embedder = embedding_service
    
    def retrieve(self, query: str, k: int = 5) -> List[Dict]:
        """Retrieval básico."""
        query_embedding = self.embedder.embed(query)
        results = self.store.search(query_embedding, n_results=k)
        
        return [
            {"content": doc, "score": score, "metadata": meta}
            for doc, score, meta in zip(
                results["documents"][0],
                results["distances"][0],
                results["metadatas"][0]
            )
        ]
    
    def retrieve_with_rerank(self, query: str, k: int = 5, 
                             initial_k: int = 20) -> List[Dict]:
        """Retrieval con reranking."""
        # Retrieval inicial amplio
        candidates = self.retrieve(query, k=initial_k)
        
        # Reranking con cross-encoder
        reranked = self._rerank(query, candidates)
        
        return reranked[:k]
    
    def _rerank(self, query: str, docs: List[Dict]) -> List[Dict]:
        """Reranking con modelo cross-encoder."""
        from sentence_transformers import CrossEncoder
        
        model = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")
        
        pairs = [(query, doc["content"]) for doc in docs]
        scores = model.predict(pairs)
        
        for doc, score in zip(docs, scores):
            doc["rerank_score"] = float(score)
        
        return sorted(docs, key=lambda x: x["rerank_score"], reverse=True)
```

---

## Generación

```python
# generation.py
"""Generación de respuestas."""
from typing import List, Dict
import logging

logger = logging.getLogger(__name__)


class RAGGenerator:
    """Generador RAG."""
    
    PROMPT_TEMPLATE = """
Usa la siguiente información para responder la pregunta.
Si no puedes responder basándote en el contexto, di "No tengo información suficiente".

Contexto:
{context}

Pregunta: {question}

Respuesta:
"""
    
    def __init__(self, llm, retriever):
        self.llm = llm
        self.retriever = retriever
    
    def generate(self, question: str, k: int = 5) -> Dict:
        """Genera respuesta con RAG."""
        # Retrieve
        docs = self.retriever.retrieve(question, k=k)
        
        # Format context
        context = "\n\n".join([
            f"[{i+1}] {doc['content']}"
            for i, doc in enumerate(docs)
        ])
        
        # Generate
        prompt = self.PROMPT_TEMPLATE.format(
            context=context,
            question=question
        )
        
        response = self.llm.complete(prompt)
        
        return {
            "answer": response,
            "sources": docs
        }
```

---

## Optimizaciones

| Técnica | Beneficio |
|---------|-----------|
| **Chunking óptimo** | Balance contexto/precisión |
| **Overlap** | Mantener contexto entre chunks |
| **Reranking** | Mejor precisión |
| **Caching embeddings** | Reducir latencia y costos |
| **Hybrid search** | Combinar semántico + keyword |

---

## Conceptos Relacionados

- [[Embeddings Deep Dive]] - Embeddings en detalle
- [[Vector Databases]] - Bases de datos vectoriales
- [[Chunking Strategies]] - Estrategias de chunking
- [[How LLMs Work]] - Cómo funcionan LLMs
- [[AI Concepts]] - Índice principal

---

*"RAG gives LLMs access to the world's knowledge."*
