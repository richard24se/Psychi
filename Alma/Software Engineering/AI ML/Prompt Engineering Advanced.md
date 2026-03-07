# Prompt Engineering Advanced 💡

> Técnicas avanzadas de prompt engineering.

---

## Técnicas

| Técnica | Ejemplo |
|---------|---------|
| **Zero-shot** | "Classify this text: ..." |
| **Few-shot** | "Examples: ... Now classify: ..." |
| **Chain-of-Thought** | "Think step by step" |
| **Self-consistency** | Múltiples respuestas, vote |
| **Tree-of-Thought** | Explore multiple paths |
| **ReAct** | Reason + Act alternating |

---

## Structured Output

```python
response = client.chat.completions.create(
    model="gpt-4o",
    response_format={"type": "json_object"},
    messages=[{
        "role": "system",
        "content": "Return JSON with keys: sentiment, score, keywords"
    }, {
        "role": "user",
        "content": "Analyze: This product is amazing!"
    }],
)
```

---

## System Prompt Pattern

```
You are a [ROLE] expert.
Your task is to [TASK].
Follow these rules:
1. [RULE_1]
2. [RULE_2]
Output format: [FORMAT]
```

---

## Conceptos Relacionados

- [[LLM Fundamentals]] - LLMs
- [[RAG Architecture]] - RAG
- [[AI Agents and Multi-Agent Systems]] - Agents

---

*"The prompt is the program."*
