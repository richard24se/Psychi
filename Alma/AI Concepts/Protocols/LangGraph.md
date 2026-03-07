# LangGraph ⛓️

> Framework de Google/LangChain para agentes con estado y flujos cíclicos.

---

## Concepto

```
LangChain: Chains (lineal) → LangGraph: Graphs (cíclico)

     ┌──────┐
     │ Start│
     └──┬───┘
        ▼
   ┌────────┐     ┌──────────┐
   │ Agent  │────→│  Tools   │
   └────┬───┘     └────┬─────┘
        │              │
        │◄─────────────┘ (loop)
        ▼
   ┌────────┐
   │  End   │
   └────────┘
```

---

## Basics

```python
from langgraph.graph import StateGraph, MessagesState, START, END

# Definir grafo
builder = StateGraph(MessagesState)

# Agregar nodos
builder.add_node("agent", call_agent)
builder.add_node("tools", call_tools)

# Definir edges
builder.add_edge(START, "agent")
builder.add_conditional_edges("agent", should_continue, {
    "tools": "tools",
    "end": END
})
builder.add_edge("tools", "agent")  # Loop back

graph = builder.compile()
result = graph.invoke({"messages": [("user", "Search for X")]})
```

---

## Features

| Feature | Descripción |
|---------|-------------|
| **State** | Estado compartido entre nodos |
| **Cycles** | Loops (agent ↔ tools) |
| **Checkpoints** | Persistencia de estado |
| **Human-in-loop** | Pausa para aprobación humana |
| **Streaming** | Stream de tokens y eventos |

---

## Conceptos Relacionados

- [[LangGraph Multi-Agent]] - Multi-agente
- [[LangChain Framework]] - LangChain
- [[ReAct Pattern]] - ReAct
- [[AI Concepts]] - Índice

---

*"LangGraph: stateful, cyclical agent workflows."*
