# 03 - Human-in-the-Loop

## Interrumpiendo para Input Humano

LangGraph permite pausar la ejecución, solicitar input humano, y reanudar.

## Código Completo y Ejecutable

```python
"""
Human-in-the-Loop en LangGraph
==============================
Interrumpir para aprobación humana.
"""

from typing import TypedDict, Annotated, Literal
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver
import operator


class ApprovalState(TypedDict):
    """Estado para workflow con aprobación."""
    request: str
    analysis: str
    human_approval: bool | None
    final_action: str
    history: Annotated[list[str], operator.add]


# === NODOS ===

def analyze_request(state: ApprovalState) -> dict:
    """Analiza la solicitud."""
    request = state["request"]
    
    # Simular análisis
    if "urgente" in request.lower():
        risk = "ALTO"
    elif "importante" in request.lower():
        risk = "MEDIO"
    else:
        risk = "BAJO"
    
    analysis = f"Solicitud analizada. Nivel de riesgo: {risk}"
    
    return {
        "analysis": analysis,
        "history": [f"🔍 {analysis}"]
    }


def request_approval(state: ApprovalState) -> dict:
    """Prepara la solicitud de aprobación."""
    return {
        "history": ["⏳ Esperando aprobación humana..."]
    }


def execute_approved(state: ApprovalState) -> dict:
    """Ejecuta la acción aprobada."""
    return {
        "final_action": "✅ Acción ejecutada exitosamente",
        "history": ["🚀 Ejecutando acción aprobada"]
    }


def handle_rejected(state: ApprovalState) -> dict:
    """Maneja el rechazo."""
    return {
        "final_action": "❌ Acción cancelada por el usuario",
        "history": ["🛑 Solicitud rechazada"]
    }


# === ROUTING ===

def check_approval(state: ApprovalState) -> Literal["approved", "rejected"]:
    """Verifica la aprobación humana."""
    if state.get("human_approval"):
        return "approved"
    return "rejected"


# === CONSTRUIR GRAFO ===

def build_approval_graph():
    graph = StateGraph(ApprovalState)
    
    graph.add_node("analyze", analyze_request)
    graph.add_node("request_approval", request_approval)
    graph.add_node("execute", execute_approved)
    graph.add_node("reject", handle_rejected)
    
    graph.add_edge(START, "analyze")
    graph.add_edge("analyze", "request_approval")
    
    # ⭐ CONDITIONAL EDGE DESPUÉS DE APROBACIÓN
    graph.add_conditional_edges(
        source="request_approval",
        path=check_approval,
        path_map={
            "approved": "execute",
            "rejected": "reject"
        }
    )
    
    graph.add_edge("execute", END)
    graph.add_edge("reject", END)
    
    checkpointer = MemorySaver()
    
    # ⭐ INTERRUPT BEFORE - Pausa ANTES del nodo
    return graph.compile(
        checkpointer=checkpointer,
        interrupt_before=["request_approval"]  # Aquí se detiene
    )


# === EJECUTAR ===

if __name__ == "__main__":
    app = build_approval_graph()
    config = {"configurable": {"thread_id": "approval-123"}}
    
    initial_state = {
        "request": "Transferir $10,000 - URGENTE",
        "analysis": "",
        "human_approval": None,
        "final_action": "",
        "history": []
    }
    
    print("=== Workflow con Aprobación Humana ===\n")
    
    # Fase 1: Ejecutar hasta la interrupción
    print("--- Fase 1: Análisis ---")
    result = app.invoke(initial_state, config)
    
    for entry in result["history"]:
        print(f"  {entry}")
    
    print(f"\n📋 Análisis: {result['analysis']}")
    
    # Simular interrupción
    print("\n⚠️  EJECUCIÓN PAUSADA - Esperando aprobación humana")
    print()
    
    # Simular input humano
    user_input = input("¿Aprobar la acción? (s/n): ").lower()
    approved = user_input == 's'
    
    # Fase 2: Actualizar estado con la decisión humana
    print("\n--- Fase 2: Procesando decisión ---")
    app.update_state(
        config, 
        {"human_approval": approved},
        as_node="request_approval"  # Actuar como si viniera de este nodo
    )
    
    # Fase 3: Continuar ejecución
    final_result = app.invoke(None, config)  # None = continuar desde checkpoint
    
    for entry in final_result["history"]:
        print(f"  {entry}")
    
    print(f"\n🏁 Resultado: {final_result['final_action']}")
```

## Salida Esperada (Aprobado)

```
=== Workflow con Aprobación Humana ===

--- Fase 1: Análisis ---
  🔍 Solicitud analizada. Nivel de riesgo: ALTO

📋 Análisis: Solicitud analizada. Nivel de riesgo: ALTO

⚠️  EJECUCIÓN PAUSADA - Esperando aprobación humana

¿Aprobar la acción? (s/n): s

--- Fase 2: Procesando decisión ---
  ⏳ Esperando aprobación humana...
  🚀 Ejecutando acción aprobada

🏁 Resultado: ✅ Acción ejecutada exitosamente
```

## Tipos de Interrupción

### `interrupt_before`
Pausa ANTES de ejecutar el nodo:
```python
graph.compile(
    checkpointer=checkpointer,
    interrupt_before=["risky_node"]
)
```

### `interrupt_after`
Pausa DESPUÉS de ejecutar el nodo:
```python
graph.compile(
    checkpointer=checkpointer,
    interrupt_after=["analysis_node"]  # Pausa después del análisis
)
```

## Flujo del HITL

```
┌─────────────────────────────────────────────┐
│ 1. invoke() ejecuta hasta interrupt_before  │
└─────────────────┬───────────────────────────┘
                  ▼
┌─────────────────────────────────────────────┐
│ 2. Obtener estado: app.get_state(config)    │
└─────────────────┬───────────────────────────┘
                  ▼
┌─────────────────────────────────────────────┐
│ 3. Mostrar al humano y obtener input        │
└─────────────────┬───────────────────────────┘
                  ▼
┌─────────────────────────────────────────────┐
│ 4. Actualizar: app.update_state(config, ..) │
└─────────────────┬───────────────────────────┘
                  ▼
┌─────────────────────────────────────────────┐
│ 5. Continuar: app.invoke(None, config)      │
└─────────────────────────────────────────────┘
```

---

[← Anterior](02_checkpointing.md) | [Siguiente: 04 - Tool Calling →](04_tool_calling.md)
