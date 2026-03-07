# OpenAI Assistants API 🤖

> API de OpenAI para crear agentes con tools, files, y code interpreter.

---

## Concepto

```
Assistant = Instructions + Model + Tools

┌──────────────────────────────────┐
│          Assistant               │
│  ┌──────────────────────────┐   │
│  │ Instructions (system)    │   │
│  ├──────────────────────────┤   │
│  │ Tools:                   │   │
│  │  - Code Interpreter      │   │
│  │  - File Search            │   │
│  │  - Function Calling       │   │
│  ├──────────────────────────┤   │
│  │ Thread (conversación)     │   │
│  └──────────────────────────┘   │
└──────────────────────────────────┘
```

---

## Ejemplo

```python
from openai import OpenAI

client = OpenAI()

# Crear assistant
assistant = client.beta.assistants.create(
    name="Data Analyst",
    instructions="You are a data analyst. Analyze data and create charts.",
    model="gpt-4o",
    tools=[
        {"type": "code_interpreter"},
        {"type": "file_search"}
    ]
)

# Crear thread
thread = client.beta.threads.create()

# Enviar mensaje
client.beta.threads.messages.create(
    thread_id=thread.id,
    role="user",
    content="Analyze this dataset and create a chart"
)

# Ejecutar
run = client.beta.threads.runs.create(
    thread_id=thread.id,
    assistant_id=assistant.id
)
```

---

## Tools

| Tool | Función |
|------|---------|
| **Code Interpreter** | Ejecuta Python en sandbox |
| **File Search** | RAG sobre archivos subidos |
| **Function Calling** | Llama tus funciones |

---

## Conceptos Relacionados

- [[OpenAI SDK]] - SDK base
- [[Function Calling]] - Function calling
- [[Tool Use Patterns]] - Herramientas
- [[AI Concepts]] - Índice

---

*"Assistants API: stateful AI agents by OpenAI."*
