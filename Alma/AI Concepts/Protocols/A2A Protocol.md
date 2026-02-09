# A2A Protocol 🤝

> Agent to Agent communication protocol.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                      A2A Protocol                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Agent A ──────────JSON-RPC──────────→ Agent B                  │
│     │                                      │                    │
│     ├─ tasks/send                         ├─ Process task       │
│     ├─ tasks/get                          ├─ Store result       │
│     └─ tasks/cancel                       └─ Return result      │
│                                                                  │
│  Discovery: /.well-known/agent.json                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Agent Card

```json
// /.well-known/agent.json
{
  "name": "Research Agent",
  "description": "Busca y analiza información",
  "url": "https://agent.example.com",
  "capabilities": [
    {"name": "web_search", "description": "Busca en la web"},
    {"name": "summarize", "description": "Resume documentos"}
  ],
  "authentication": {
    "type": "bearer"
  }
}
```

---

## Task Request

```python
import httpx


async def send_task(agent_url: str, task: dict) -> str:
    """Envía tarea a otro agente."""
    async with httpx.AsyncClient() as client:
        response = await client.post(
            f"{agent_url}/tasks/send",
            json={
                "task": task,
                "callback_url": "https://my-agent.com/callback"
            }
        )
        return response.json()["task_id"]


async def get_result(agent_url: str, task_id: str) -> dict:
    """Obtiene resultado de tarea."""
    async with httpx.AsyncClient() as client:
        response = await client.get(f"{agent_url}/tasks/{task_id}")
        return response.json()
```

---

## Conceptos Relacionados

- [[MCP Protocol]] - Model Context Protocol
- [[Multi-Agent Systems]] - Sistemas multiagente
- [[Tool Use Patterns]] - Herramientas
- [[AI Concepts]] - Índice

---

*"Agents talking to agents."*
