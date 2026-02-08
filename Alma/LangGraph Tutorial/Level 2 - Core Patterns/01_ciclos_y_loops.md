# 01 - Ciclos y Loops

## Agentes que Iteran

Los agentes reales necesitan loops. Piensan, actúan, observan, y repiten hasta completar la tarea.

## Código Completo y Ejecutable

```python
"""
Ciclos en LangGraph
===================
Grafo con loop que itera hasta completar una condición.
"""

from typing import TypedDict, Annotated, Literal
from langgraph.graph import StateGraph, START, END
import operator
import random


class IterativeState(TypedDict):
    """Estado para procesamiento iterativo."""
    target: int           # Número objetivo
    current: int          # Valor actual
    attempts: int         # Intentos realizados
    max_attempts: int     # Máximo de intentos
    history: Annotated[list[str], operator.add]
    status: str


# === NODOS ===

def initialize(state: IterativeState) -> dict:
    """Inicializa el proceso."""
    return {
        "current": 0,
        "attempts": 0,
        "history": [f"🎯 Objetivo: alcanzar {state['target']}"],
        "status": "running"
    }


def attempt_step(state: IterativeState) -> dict:
    """Intenta acercarse al objetivo."""
    current = state["current"]
    target = state["target"]
    attempts = state["attempts"]
    
    # Simular progreso variable
    progress = random.randint(1, 5)
    new_current = current + progress
    
    msg = f"📈 Intento {attempts + 1}: {current} + {progress} = {new_current}"
    
    return {
        "current": new_current,
        "attempts": attempts + 1,
        "history": [msg]
    }


def evaluate(state: IterativeState) -> dict:
    """Evalúa el estado actual."""
    current = state["current"]
    target = state["target"]
    
    if current >= target:
        return {
            "history": [f"✅ ¡Objetivo alcanzado! ({current} >= {target})"],
            "status": "completed"
        }
    else:
        remaining = target - current
        return {
            "history": [f"🔄 Faltan {remaining} para el objetivo"],
            "status": "running"
        }


def finalize_success(state: IterativeState) -> dict:
    """Finaliza con éxito."""
    return {
        "history": [f"🏆 Completado en {state['attempts']} intentos"]
    }


def finalize_failure(state: IterativeState) -> dict:
    """Finaliza por exceder intentos."""
    return {
        "history": [f"❌ Falló después de {state['attempts']} intentos"],
        "status": "failed"
    }


# === FUNCIÓN DE ROUTING ===

def should_continue(state: IterativeState) -> Literal["continue", "success", "failure"]:
    """Decide si continuar el loop."""
    if state["status"] == "completed":
        return "success"
    elif state["attempts"] >= state["max_attempts"]:
        return "failure"
    else:
        return "continue"


# === CONSTRUIR GRAFO CON CICLO ===

def build_iterative_graph():
    graph = StateGraph(IterativeState)
    
    # Nodos
    graph.add_node("initialize", initialize)
    graph.add_node("attempt", attempt_step)
    graph.add_node("evaluate", evaluate)
    graph.add_node("success", finalize_success)
    graph.add_node("failure", finalize_failure)
    
    # Flujo inicial
    graph.add_edge(START, "initialize")
    graph.add_edge("initialize", "attempt")
    graph.add_edge("attempt", "evaluate")
    
    # ⭐ EDGE CONDICIONAL QUE CREA EL LOOP
    graph.add_conditional_edges(
        source="evaluate",
        path=should_continue,
        path_map={
            "continue": "attempt",   # 🔄 LOOP: vuelve a attempt
            "success": "success",
            "failure": "failure"
        }
    )
    
    # Finales
    graph.add_edge("success", END)
    graph.add_edge("failure", END)
    
    return graph.compile()


# === EJECUTAR ===

if __name__ == "__main__":
    app = build_iterative_graph()
    
    initial_state = {
        "target": 15,           # Queremos llegar a 15
        "current": 0,
        "attempts": 0,
        "max_attempts": 10,     # Máximo 10 intentos
        "history": [],
        "status": "pending"
    }
    
    print("=== Agente Iterativo ===\n")
    
    result = app.invoke(initial_state)
    
    print("Historia de ejecución:")
    for entry in result["history"]:
        print(f"  {entry}")
    
    print(f"\nEstado final: {result['status']}")
    print(f"Valor alcanzado: {result['current']}")
```

## Salida Esperada

```
=== Agente Iterativo ===

Historia de ejecución:
  🎯 Objetivo: alcanzar 15
  📈 Intento 1: 0 + 3 = 3
  🔄 Faltan 12 para el objetivo
  📈 Intento 2: 3 + 4 = 7
  🔄 Faltan 8 para el objetivo
  📈 Intento 3: 7 + 5 = 12
  🔄 Faltan 3 para el objetivo
  📈 Intento 4: 12 + 4 = 16
  ✅ ¡Objetivo alcanzado! (16 >= 15)
  🏆 Completado en 4 intentos

Estado final: completed
Valor alcanzado: 16
```

## Anatomía del Loop

```
         ┌─────────────┐
         │ initialize  │
         └──────┬──────┘
                ▼
    ╭───────────────────────╮
    │  ┌─────────────┐      │
    │  │   attempt   │◄─────╯
    │  └──────┬──────┘     
    │         ▼            
    │  ┌─────────────┐      
    │  │  evaluate   │      
    │  └──────┬──────┘      
    │         ▼            
    ╰─ continue? ──────────╮
              │            │
         success       failure
              ▼            ▼
         ┌───────┐    ┌───────┐
         │success│    │failure│
         └───┬───┘    └───┬───┘
              └────────────┘
                    ▼
               ┌─────────┐
               │   END   │
               └─────────┘
```

## Patrones de Loop

### Loop con Contador
```python
def should_continue(state):
    return "loop" if state["count"] < 10 else "exit"
```

### Loop con Condición de Éxito
```python
def should_continue(state):
    if state["goal_reached"]:
        return "success"
    return "continue"
```

### Loop con Timeout
```python
def should_continue(state):
    if time.time() - state["start_time"] > 60:
        return "timeout"
    return "continue"
```

---

[← Level 1](../Level%201%20-%20Fundamentals/README.md) | [Siguiente: 02 - Checkpointing →](02_checkpointing.md)
