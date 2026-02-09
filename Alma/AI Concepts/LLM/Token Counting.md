# Token Counting 🔢

> Contar y optimizar tokens en LLMs.

---

## tiktoken (OpenAI)

```python
import tiktoken


# Encoding por modelo
encoding = tiktoken.encoding_for_model("gpt-4o")

# Contar tokens
text = "Hello, how are you?"
tokens = encoding.encode(text)
print(len(tokens))  # 5

# Decode
decoded = encoding.decode(tokens)
```

---

## Estimación de Costos

```python
PRICING = {
    "gpt-4o": {"input": 5.0, "output": 15.0},  # per 1M tokens
    "gpt-4o-mini": {"input": 0.15, "output": 0.60},
    "claude-3-sonnet": {"input": 3.0, "output": 15.0}
}


def estimate_cost(model: str, input_tokens: int, output_tokens: int) -> float:
    prices = PRICING[model]
    input_cost = (input_tokens / 1_000_000) * prices["input"]
    output_cost = (output_tokens / 1_000_000) * prices["output"]
    return input_cost + output_cost


# Ejemplo
cost = estimate_cost("gpt-4o", 1000, 500)
print(f"${cost:.4f}")
```

---

## Truncar Texto

```python
def truncate_to_tokens(text: str, max_tokens: int, model: str = "gpt-4o") -> str:
    encoding = tiktoken.encoding_for_model(model)
    tokens = encoding.encode(text)
    
    if len(tokens) <= max_tokens:
        return text
    
    truncated_tokens = tokens[:max_tokens]
    return encoding.decode(truncated_tokens)
```

---

## Contar Mensajes

```python
def count_messages_tokens(messages: list[dict], model: str) -> int:
    encoding = tiktoken.encoding_for_model(model)
    
    tokens = 3  # Base overhead
    for message in messages:
        tokens += 4  # Message overhead
        tokens += len(encoding.encode(message["content"]))
    
    return tokens
```

---

## Conceptos Relacionados

- [[Context Window Management]] - Window
- [[LLM Cost Optimization]] - Costs
- [[Chunking Strategies]] - Splitting
- [[AI Concepts]] - Índice

---

*"Every token has a cost."*
