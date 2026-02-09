# Query Expansion 🔄

> Enriquecer queries para mejor retrieval.

---

## Técnicas

```
┌─────────────────────────────────────────────────────────────────┐
│                   Query Expansion                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Synonyms         │  LLM Generation    │  HyDE                  │
│  ────────         │  ──────────────    │  ────                  │
│  "car" → "auto"   │  Rewrite query     │  Generate hypothetical │
│                   │  with variations    │  document, search it   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## LLM Query Rewriting

```python
async def expand_query(query: str) -> list[str]:
    prompt = f"""
Generate 3 alternative versions of this search query that capture the same intent:

Query: {query}

Alternatives:
1.
2.
3.
"""
    response = await llm.generate(prompt)
    alternatives = parse_alternatives(response)
    
    return [query] + alternatives
```

---

## HyDE (Hypothetical Document Embeddings)

```python
async def hyde_search(query: str, k: int = 5):
    # 1. Generar documento hipotético
    hypothetical = await llm.generate(
        f"Write a paragraph that would answer: {query}"
    )
    
    # 2. Embed el documento hipotético
    hyde_embedding = embed(hypothetical)
    
    # 3. Buscar con ese embedding
    results = await vector_store.search(hyde_embedding, k=k)
    
    return results
```

---

## Multi-Query

```python
async def multi_query_rag(query: str):
    # Generar múltiples queries
    queries = await expand_query(query)
    
    # Buscar con cada una
    all_results = []
    for q in queries:
        results = await search(q, k=5)
        all_results.extend(results)
    
    # Deduplicate y rankear
    unique_results = deduplicate(all_results)
    
    return unique_results[:10]
```

---

## Conceptos Relacionados

- [[Semantic Search]] - Search
- [[Reranking]] - Rerank
- [[RAG - Retrieval Augmented Generation]] - RAG
- [[AI Concepts]] - Índice

---

*"Better queries, better results."*
