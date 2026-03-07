# AI Application Patterns 🏗️

> Patrones de arquitectura para aplicaciones de AI.

---

## Patterns

| Patrón | Descripción |
|--------|-------------|
| **RAG** | Retrieve context → Generate |
| **Agent** | LLM + Tools + Memory |
| **Chain** | Sequence of LLM calls |
| **Map-Reduce** | Process chunks → Aggregate |
| **Self-ask** | LLM generates sub-questions |
| **Guardrails** | Input/output validation |

---

## Guardrails

```python
from pydantic import BaseModel, validator

class SafeOutput(BaseModel):
    content: str
    is_safe: bool
    
    @validator('content')
    def check_pii(cls, v):
        if contains_pii(v):
            raise ValueError("Output contains PII")
        return v

def guarded_llm_call(prompt):
    response = llm.invoke(prompt)
    output = SafeOutput(content=response, is_safe=not is_harmful(response))
    if not output.is_safe:
        return "I cannot provide that information."
    return output.content
```

---

## Cost vs Quality

```
High Quality ──────── GPT-4o ─────── $$$
                        ↑
                   Fine-tuned 3.5 ── $$
                        ↑
                   GPT-4o-mini ──── $
                        ↑
Low Cost ──────── Local (Ollama) ── Free
```

---

## Conceptos Relacionados

- [[AI Agents and Multi-Agent Systems]] - Agents
- [[RAG Architecture]] - RAG
- [[LangChain Framework]] - LangChain

---

*"AI patterns: compose intelligence."*
