# 03 - Streaming

## Respuestas en Tiempo Real

Streaming permite enviar resultados parciales mientras el grafo se ejecuta.

## Código Completo y Ejecutable

```python
"""
Streaming en LangGraph
======================
Obtener outputs en tiempo real durante la ejecución.
"""

from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, START, END
import operator
import time


class StreamingState(TypedDict):
    """Estado para demostrar streaming."""
    query: str
    chunks: Annotated[list[str], operator.add]
    current_step: str


# === NODOS ===

def step_analyze(state: StreamingState) -> dict:
    """Paso de análisis."""
    time.sleep(0.3)  # Simular trabajo
    return {
        "chunks": ["📊 Analizando query..."],
        "current_step": "analyze"
    }


def step_search(state: StreamingState) -> dict:
    """Paso de búsqueda."""
    time.sleep(0.3)
    return {
        "chunks": ["🔍 Buscando información..."],
        "current_step": "search"
    }


def step_process(state: StreamingState) -> dict:
    """Paso de procesamiento."""
    time.sleep(0.3)
    return {
        "chunks": ["⚙️ Procesando datos..."],
        "current_step": "process"
    }


def step_generate(state: StreamingState) -> dict:
    """Paso de generación (simula chunks de texto)."""
    chunks = []
    words = ["Este", "es", "el", "resultado", "final", "del", "proceso."]
    
    for word in words:
        time.sleep(0.1)  # Simular generación token por token
        chunks.append(word)
    
    return {
        "chunks": [" ".join(chunks)],
        "current_step": "generate"
    }


# === GRAFO ===

def build_streaming_graph():
    graph = StateGraph(StreamingState)
    
    graph.add_node("analyze", step_analyze)
    graph.add_node("search", step_search)
    graph.add_node("process", step_process)
    graph.add_node("generate", step_generate)
    
    graph.add_edge(START, "analyze")
    graph.add_edge("analyze", "search")
    graph.add_edge("search", "process")
    graph.add_edge("process", "generate")
    graph.add_edge("generate", END)
    
    return graph.compile()


# === EJECUTAR CON STREAMING ===

if __name__ == "__main__":
    app = build_streaming_graph()
    
    initial_state = {
        "query": "¿Cómo funciona el streaming?",
        "chunks": [],
        "current_step": ""
    }
    
    print("=== Streaming Demo ===\n")
    print(f"Query: {initial_state['query']}\n")
    
    # === MÉTODO 1: Stream de estados ===
    print("--- Streaming de Estados ---")
    
    for state_update in app.stream(initial_state):
        # state_update es un dict {node_name: state}
        for node, state in state_update.items():
            step = state.get("current_step", "")
            chunks = state.get("chunks", [])
            if chunks:
                print(f"  [{node}] {chunks[-1] if isinstance(chunks[-1], str) else chunks[-1]}")
    
    print("\n--- Streaming con stream_mode='values' ---")
    
    # === MÉTODO 2: Solo valores finales de cada paso ===
    for state in app.stream(initial_state, stream_mode="values"):
        step = state.get("current_step", "")
        if step:
            print(f"  Paso completado: {step}")
    
    print("\n--- Streaming con stream_mode='updates' ---")
    
    # === MÉTODO 3: Solo los updates (diferencias) ===
    for update in app.stream(initial_state, stream_mode="updates"):
        for node, changes in update.items():
            print(f"  [{node}] cambió: {list(changes.keys())}")
    
    print("\n=== Fin del Streaming ===")
```

## Salida Esperada

```
=== Streaming Demo ===

Query: ¿Cómo funciona el streaming?

--- Streaming de Estados ---
  [analyze] 📊 Analizando query...
  [search] 🔍 Buscando información...
  [process] ⚙️ Procesando datos...
  [generate] Este es el resultado final del proceso.

--- Streaming con stream_mode='values' ---
  Paso completado: analyze
  Paso completado: search
  Paso completado: process
  Paso completado: generate

--- Streaming con stream_mode='updates' ---
  [analyze] cambió: ['chunks', 'current_step']
  [search] cambió: ['chunks', 'current_step']
  [process] cambió: ['chunks', 'current_step']
  [generate] cambió: ['chunks', 'current_step']

=== Fin del Streaming ===
```

## Modos de Streaming

| Modo | Descripción |
|------|-------------|
| `"values"` | Estado completo después de cada nodo |
| `"updates"` | Solo las diferencias (updates) |
| `"messages"` | Para mensajes de chat |

## Streaming Async

```python
async def stream_async():
    async for update in app.astream(state):
        process(update)

# O con async generator
async for chunk in app.astream_events(state, version="v2"):
    if chunk["event"] == "on_chat_model_stream":
        print(chunk["data"]["chunk"].content, end="")
```

---

[← Anterior](02_subgrafos.md) | [Siguiente: 04 - Manejo de Errores →](04_manejo_errores.md)
