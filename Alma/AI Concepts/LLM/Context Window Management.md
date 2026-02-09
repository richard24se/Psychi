# Context Window Management 📏

> Optimizar el uso del contexto limitado de LLMs.

---

## Límites de Contexto

| Modelo | Contexto | Output Max |
|--------|----------|------------|
| GPT-4o | 128K | 16K |
| GPT-4o-mini | 128K | 16K |
| Claude 3.5 | 200K | 8K |
| Gemini 1.5 Pro | 2M | 8K |
| Llama 3.1 | 128K | - |

---

## Contar Tokens

```python
# token_counting.py
"""Contar tokens con tiktoken."""
import tiktoken


def count_tokens(text: str, model: str = "gpt-4o") -> int:
    """Cuenta tokens para un modelo."""
    encoding = tiktoken.encoding_for_model(model)
    return len(encoding.encode(text))


def count_messages_tokens(messages: list[dict], model: str = "gpt-4o") -> int:
    """Cuenta tokens de mensajes de chat."""
    encoding = tiktoken.encoding_for_model(model)
    
    tokens = 3  # Overhead por mensaje
    for message in messages:
        tokens += 4  # Role overhead
        for key, value in message.items():
            tokens += len(encoding.encode(str(value)))
    
    return tokens


# Uso
text = "Hello, how are you?"
print(f"Tokens: {count_tokens(text)}")  # ~6

messages = [
    {"role": "system", "content": "You are helpful."},
    {"role": "user", "content": "Hello!"}
]
print(f"Messages tokens: {count_messages_tokens(messages)}")
```

---

## Estrategias de Optimización

```python
# optimization.py
"""Estrategias de optimización de contexto."""


# 1. Truncar mensajes antiguos
def truncate_history(messages: list, max_tokens: int) -> list:
    """Mantiene solo mensajes recientes que caben."""
    total = 0
    kept = []
    
    # Mantener system siempre
    system = [m for m in messages if m["role"] == "system"]
    
    # Recorrer de más reciente a más antiguo
    for msg in reversed(messages):
        if msg["role"] == "system":
            continue
        
        msg_tokens = count_tokens(msg["content"])
        if total + msg_tokens > max_tokens:
            break
        
        kept.insert(0, msg)
        total += msg_tokens
    
    return system + kept


# 2. Resumir historial
async def summarize_history(messages: list, client) -> str:
    """Resume el historial de conversación."""
    history = "\n".join([f"{m['role']}: {m['content']}" for m in messages])
    
    response = await client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": "Resume esta conversación en 2-3 oraciones."},
            {"role": "user", "content": history}
        ],
        max_tokens=200
    )
    
    return response.choices[0].message.content


# 3. Sliding window con resumen
class ConversationManager:
    def __init__(self, max_tokens: int = 8000):
        self.max_tokens = max_tokens
        self.messages = []
        self.summary = ""
    
    def add_message(self, role: str, content: str):
        self.messages.append({"role": role, "content": content})
        self._optimize()
    
    def _optimize(self):
        total = count_messages_tokens(self.messages)
        
        if total > self.max_tokens:
            # Resumir primeros mensajes
            to_summarize = self.messages[:len(self.messages)//2]
            self.summary = summarize_history(to_summarize)
            self.messages = self.messages[len(self.messages)//2:]
    
    def get_context(self) -> list:
        context = []
        if self.summary:
            context.append({
                "role": "system",
                "content": f"Resumen previo: {self.summary}"
            })
        return context + self.messages
```

---

## RAG para Extender Contexto

```python
# rag_context.py
"""Usar RAG para contexto relevante."""

async def get_relevant_context(query: str, k: int = 5) -> str:
    """Obtiene contexto relevante de vector DB."""
    results = await vector_db.query(query, top_k=k)
    
    context = "\n\n".join([r.content for r in results])
    
    # Verificar que cabe en contexto
    context_tokens = count_tokens(context)
    if context_tokens > 4000:  # Límite autoimpuesto
        context = truncate_to_tokens(context, 4000)
    
    return context


async def chat_with_rag(user_message: str):
    context = await get_relevant_context(user_message)
    
    messages = [
        {"role": "system", "content": f"Contexto:\n{context}"},
        {"role": "user", "content": user_message}
    ]
    
    return await client.chat.completions.create(
        model="gpt-4o",
        messages=messages
    )
```

---

## Conceptos Relacionados

- [[Token Optimization]] - Reducir tokens
- [[RAG - Retrieval Augmented Generation]] - Contexto externo
- [[Prompt Engineering]] - Prompts eficientes
- [[AI Concepts]] - Índice principal

---

*"Manage context wisely - it's your most limited resource."*
