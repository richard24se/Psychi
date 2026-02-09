# Agent Memory Systems 🧠

> Memoria a corto y largo plazo para agentes LLM.

---

## Tipos de Memoria

```
┌─────────────────────────────────────────────────────────────────┐
│                     Agent Memory Types                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Short-term        │  Long-term         │  Episodic             │
│  ─────────────     │  ──────────        │  ─────────            │
│  Conversation      │  Vector DB         │  Experiences          │
│  Context window    │  Persistent        │  Past interactions    │
│  Session-based     │  Searchable        │  Learning             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Buffer Memory

```python
from collections import deque


class BufferMemory:
    """Memoria de conversación con límite."""
    
    def __init__(self, max_messages: int = 20):
        self.messages = deque(maxlen=max_messages)
    
    def add(self, role: str, content: str):
        self.messages.append({"role": role, "content": content})
    
    def get_context(self) -> list:
        return list(self.messages)
    
    def clear(self):
        self.messages.clear()
```

---

## Summary Memory

```python
class SummaryMemory:
    """Resume conversación cuando excede límite."""
    
    def __init__(self, llm_client, max_tokens: int = 2000):
        self.client = llm_client
        self.max_tokens = max_tokens
        self.summary = ""
        self.recent = []
    
    async def add(self, role: str, content: str):
        self.recent.append({"role": role, "content": content})
        
        if self._count_tokens() > self.max_tokens:
            await self._summarize()
    
    async def _summarize(self):
        # Resumir mensajes antiguos
        old_msgs = self.recent[:len(self.recent)//2]
        self.summary = await self.client.summarize(old_msgs)
        self.recent = self.recent[len(self.recent)//2:]
```

---

## Vector Memory

```python
class VectorMemory:
    """Memoria semántica con embeddings."""
    
    def __init__(self, vector_db):
        self.db = vector_db
    
    async def store(self, text: str, metadata: dict = None):
        await self.db.add(text, metadata=metadata)
    
    async def recall(self, query: str, k: int = 5) -> list:
        return await self.db.search(query, top_k=k)
```

---

## Conceptos Relacionados

- [[Multi-Agent Systems]] - Agentes
- [[Vector Databases]] - Almacenamiento
- [[Context Window Management]] - Contexto
- [[AI Concepts]] - Índice

---

*"Memory makes agents useful across sessions."*
