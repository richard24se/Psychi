# Few-Shot Prompting 🎯

> Enseñar con ejemplos en el prompt.

---

## Concepto

```
┌─────────────────────────────────────────────────────────────────┐
│                    Few-Shot Prompting                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Zero-Shot   │  One-Shot    │  Few-Shot                         │
│  ─────────   │  ────────    │  ─────────                        │
│  No examples │  1 example   │  2-5 examples                     │
│  Just ask    │  Show once   │  Show pattern                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Ejemplo

```python
prompt = """
Classify the sentiment of the following reviews.

Review: "This product is amazing, I love it!"
Sentiment: positive

Review: "Terrible quality, waste of money."
Sentiment: negative

Review: "It's okay, nothing special."
Sentiment: neutral

Review: "{user_review}"
Sentiment:
"""
```

---

## Best Practices

```python
# Ejemplos diversos
examples = [
    {"input": "simple case", "output": "result1"},
    {"input": "edge case", "output": "result2"},
    {"input": "complex case", "output": "result3"}
]

# Formato consistente
prompt = "\n\n".join([
    f"Input: {ex['input']}\nOutput: {ex['output']}"
    for ex in examples
])
```

---

## Dynamic Examples

```python
def select_examples(query: str, examples: list, k: int = 3) -> list:
    """Seleccionar ejemplos más relevantes."""
    # Usar embeddings para encontrar similares
    query_embedding = embed(query)
    
    scored = [
        (ex, cosine_similarity(query_embedding, embed(ex["input"])))
        for ex in examples
    ]
    
    return sorted(scored, key=lambda x: x[1], reverse=True)[:k]
```

---

## Conceptos Relacionados

- [[Prompt Engineering]] - Prompting
- [[Chain of Thought]] - Reasoning
- [[RAG - Retrieval Augmented Generation]] - Examples
- [[AI Concepts]] - Índice

---

*"Show, don't just tell."*
