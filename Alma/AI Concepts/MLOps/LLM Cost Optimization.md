# LLM Cost Optimization 💰

> Reducir costos sin sacrificar calidad.

---

## Estrategias

```
┌─────────────────────────────────────────────────────────────────┐
│                 LLM Cost Optimization                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Model Selection    │  Prompt Optimization │  Caching           │
│  ────────────────   │  ──────────────────  │  ───────           │
│  Use cheaper models │  Shorter prompts     │  Cache responses   │
│  for simple tasks   │  Remove redundancy   │  Hash similar      │
│                                                                  │
│  Batching           │  Fine-tuning         │  Routing           │
│  ────────           │  ───────────         │  ───────           │
│  Group requests     │  Smaller models      │  Route by task     │
│                     │  custom trained      │  complexity        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Model Routing

```python
def select_model(task: str, complexity: str) -> str:
    if complexity == "simple":
        return "gpt-4o-mini"  # $0.15/1M
    elif complexity == "medium":
        return "gpt-4o"  # $5/1M
    else:
        return "gpt-4o"  # Complex needs best


async def smart_complete(prompt: str):
    # Classify complexity first (cheap)
    complexity = await classify_task(prompt, model="gpt-4o-mini")
    
    # Use appropriate model
    model = select_model(prompt, complexity)
    return await generate(prompt, model=model)
```

---

## Caching

```python
import hashlib
import redis


cache = redis.Redis()


def get_cached_or_generate(prompt: str, model: str) -> str:
    # Generate hash
    key = hashlib.sha256(f"{model}:{prompt}".encode()).hexdigest()
    
    # Check cache
    cached = cache.get(key)
    if cached:
        return cached.decode()
    
    # Generate and cache
    response = generate(prompt, model)
    cache.setex(key, 3600, response)
    
    return response
```

---

## Prompt Optimization

```python
# Before: Verbose
prompt = """
I would like you to please help me by analyzing the following text 
and determining what the overall sentiment is. The text is:
{text}
"""

# After: Concise
prompt = "Sentiment (positive/negative/neutral): {text}"
```

---

## Conceptos Relacionados

- [[Token Counting]] - Counting
- [[Context Window Management]] - Window
- [[LiteLLM]] - Routing
- [[AI Concepts]] - Índice

---

*"Cheap fast calls, expensive quality calls."*
