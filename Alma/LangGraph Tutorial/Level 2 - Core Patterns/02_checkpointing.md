# 02 - Checkpointing y Persistencia

## Guardando el Estado

Checkpointing permite pausar, guardar y reanudar la ejecución del grafo.

## Código Completo y Ejecutable

```python
"""
Checkpointing en LangGraph
==========================
Persistencia de estado para pausar y reanudar.
"""

from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver
import operator


class WorkflowState(TypedDict):
    """Estado del workflow."""
    task_id: str
    steps_completed: Annotated[list[str], operator.add]
    current_step: int
    data: dict


# === NODOS ===

def step_one(state: WorkflowState) -> dict:
    """Primer paso del workflow."""
    return {
        "steps_completed": ["✅ Step 1: Inicialización completada"],
        "current_step": 1,
        "data": {"initialized": True}
    }


def step_two(state: WorkflowState) -> dict:
    """Segundo paso del workflow."""
    current_data = state.get("data", {})
    current_data["processed"] = True
    
    return {
        "steps_completed": ["✅ Step 2: Procesamiento completado"],
        "current_step": 2,
        "data": current_data
    }


def step_three(state: WorkflowState) -> dict:
    """Tercer paso del workflow."""
    current_data = state.get("data", {})
    current_data["finalized"] = True
    
    return {
        "steps_completed": ["✅ Step 3: Finalización completada"],
        "current_step": 3,
        "data": current_data
    }


# === CONSTRUIR GRAFO CON CHECKPOINTER ===

def build_workflow_graph():
    graph = StateGraph(WorkflowState)
    
    graph.add_node("step_one", step_one)
    graph.add_node("step_two", step_two)
    graph.add_node("step_three", step_three)
    
    graph.add_edge(START, "step_one")
    graph.add_edge("step_one", "step_two")
    graph.add_edge("step_two", "step_three")
    graph.add_edge("step_three", END)
    
    # ⭐ COMPILAR CON CHECKPOINTER
    checkpointer = MemorySaver()
    return graph.compile(checkpointer=checkpointer)


# === EJECUTAR ===

if __name__ == "__main__":
    app = build_workflow_graph()
    
    # Configuración del thread (identificador único)
    config = {"configurable": {"thread_id": "workflow-123"}}
    
    initial_state = {
        "task_id": "task-001",
        "steps_completed": [],
        "current_step": 0,
        "data": {}
    }
    
    print("=== Ejecutando Workflow con Checkpointing ===\n")
    
    # Ejecutar el workflow completo
    result = app.invoke(initial_state, config)
    
    print("Pasos completados:")
    for step in result["steps_completed"]:
        print(f"  {step}")
    
    print(f"\nDatos finales: {result['data']}")
    
    # === RECUPERAR ESTADO GUARDADO ===
    print("\n=== Recuperando Estado Guardado ===\n")
    
    # Obtener el estado del checkpoint
    saved_state = app.get_state(config)
    
    print(f"Estado guardado para thread: {config['configurable']['thread_id']}")
    print(f"Valores: {saved_state.values}")
    
    # === LISTAR HISTORIAL ===
    print("\n=== Historial de Estados ===\n")
    
    for i, state in enumerate(app.get_state_history(config)):
        step = state.values.get("current_step", 0)
        print(f"Checkpoint {i}: Step {step}")
```

## Salida Esperada

```
=== Ejecutando Workflow con Checkpointing ===

Pasos completados:
  ✅ Step 1: Inicialización completada
  ✅ Step 2: Procesamiento completado
  ✅ Step 3: Finalización completada

Datos finales: {'initialized': True, 'processed': True, 'finalized': True}

=== Recuperando Estado Guardado ===

Estado guardado para thread: workflow-123
Valores: {'task_id': 'task-001', 'steps_completed': [...], 'current_step': 3, 'data': {...}}

=== Historial de Estados ===

Checkpoint 0: Step 3
Checkpoint 1: Step 2
Checkpoint 2: Step 1
Checkpoint 3: Step 0
```

## Tipos de Checkpointers

### MemorySaver (En memoria)
```python
from langgraph.checkpoint.memory import MemorySaver
checkpointer = MemorySaver()
```

### SQLite (Persistente)
```python
from langgraph.checkpoint.sqlite import SqliteSaver
checkpointer = SqliteSaver.from_conn_string("checkpoints.db")
```

### PostgreSQL (Producción)
```python
from langgraph.checkpoint.postgres import PostgresSaver
checkpointer = PostgresSaver.from_conn_string(
    "postgresql://user:pass@host:5432/db"
)
```

## Casos de Uso

### 1. Pausar y Reanudar
```python
# Ejecutar hasta cierto punto
result = app.invoke(state, config)

# ... tiempo después ...

# Recuperar y continuar
saved = app.get_state(config)
continued = app.invoke(saved.values, config)
```

### 2. Rollback
```python
# Obtener estado anterior
history = list(app.get_state_history(config))
previous_state = history[2]  # Hace 2 checkpoints

# Actualizar al estado anterior
app.update_state(config, previous_state.values)
```

### 3. Múltiples Conversaciones
```python
# Thread por usuario
config_user1 = {"configurable": {"thread_id": "user-1"}}
config_user2 = {"configurable": {"thread_id": "user-2"}}

# Estados independientes
app.invoke(state1, config_user1)
app.invoke(state2, config_user2)
```

---

[← Anterior](01_ciclos_y_loops.md) | [Siguiente: 03 - Human-in-the-Loop →](03_human_in_the_loop.md)
