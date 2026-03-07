# Google ADK (Agent Development Kit) 🤖

> Framework de Google para construir agentes AI con Gemini.

---

## Concepto

```
ADK Agent = LLM + Tools + State + Instructions

┌──────────────────────────────┐
│         ADK Agent            │
│  ┌───────┐  ┌────────────┐  │
│  │ Gemini│  │   Tools     │  │
│  │  LLM  │  │ (functions) │  │
│  └───────┘  └────────────┘  │
│  ┌───────┐  ┌────────────┐  │
│  │ State │  │Instructions│  │
│  └───────┘  └────────────┘  │
└──────────────────────────────┘
```

---

## Ejemplo Básico

```python
from google.adk import Agent

agent = Agent(
    name="research_agent",
    model="gemini-2.0-flash",
    instruction="You are a research assistant. Help users find information.",
    tools=[search_web, read_document]
)

# Ejecutar
response = agent.run("Find the latest AI papers on RAG")
print(response)
```

---

## Features

| Feature | Descripción |
|---------|-------------|
| **Multi-agent** | Orquestación de múltiples agentes |
| **MCP Support** | Integración con MCP servers |
| **A2A Support** | Comunicación inter-agente |
| **Streaming** | Respuestas en streaming |
| **Memory** | Estado persistente |

---

## Conceptos Relacionados

- [[MCP Protocol]] - MCP
- [[A2A Protocol]] - A2A
- [[Google GenAI SDK]] - Gemini API
- [[AI Concepts]] - Índice

---

*"Google ADK: build AI agents with Gemini."*
