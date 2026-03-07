# RAG Architecture 🔍

> Retrieval-Augmented Generation: conectar LLMs con tus datos.

---

## Flujo RAG

```
Query → Embed → Vector Search → Top-K Documents → LLM + Context → Response
```

---

## Implementación

```python
from openai import OpenAI
import chromadb

client = OpenAI()
db = chromadb.Client()
collection = db.get_or_create_collection("docs")

def rag_query(question: str) -> str:
    # 1. Retrieve
    results = collection.query(query_texts=[question], n_results=5)
    context = "\n\n".join(results['documents'][0])
    
    # 2. Generate
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": f"Answer based on this context:\n{context}"},
            {"role": "user", "content": question},
        ],
    )
    return response.choices[0].message.content
```

---

## Chunking Strategies

| Estrategia | Uso |
|-----------|-----|
| Fixed size (512 tokens) | General purpose |
| Sentence-based | Natural language |
| Paragraph-based | Structured docs |
| Semantic chunking | Best quality |
| Recursive splitting | Long documents |

---

## Conceptos Relacionados

- [[LLM Fundamentals]] - LLMs
- [[LangChain Framework]] - LangChain
- [[Vector Databases]] - Embeddings

---

*"RAG: give your LLM a knowledge base."*
