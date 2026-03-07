# Vector Databases 🧮

> Bases de datos para embeddings y búsqueda semántica.

---

## Principales

| DB | Tipo | Features |
|----|------|----------|
| **Pinecone** | Managed | Simple, serverless |
| **Weaviate** | Open source | Multi-modal, GraphQL |
| **Qdrant** | Open source | Rust, fast |
| **Milvus** | Open source | Scalable |
| **pgvector** | PostgreSQL ext | Familiar, integrated |
| **ChromaDB** | Open source | Simple, Python-first |

---

## ChromaDB

```python
import chromadb

client = chromadb.Client()
collection = client.create_collection("documents")

# Add documents
collection.add(
    documents=["Python is great", "Go is fast", "Rust is safe"],
    ids=["doc1", "doc2", "doc3"],
    metadatas=[{"lang": "python"}, {"lang": "go"}, {"lang": "rust"}]
)

# Query (semantic search)
results = collection.query(
    query_texts=["best programming language for performance"],
    n_results=2,
)
```

---

## pgvector

```sql
CREATE EXTENSION vector;

CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding vector(1536)  -- OpenAI dimension
);

CREATE INDEX ON documents USING ivfflat (embedding vector_cosine_ops);

-- Semantic search
SELECT content, 1 - (embedding <=> $1::vector) AS similarity
FROM documents
ORDER BY embedding <=> $1::vector
LIMIT 5;
```

---

## Conceptos Relacionados

- [[Elasticsearch Deep Dive]] - Text search
- [[PostgreSQL Advanced]] - pgvector
- [[RAG Architecture]] - RAG

---

*"Vector DBs: the memory layer for AI."*
