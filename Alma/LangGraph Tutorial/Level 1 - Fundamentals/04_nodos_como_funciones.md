# 04 - Nodos como Funciones

## Los Nodos Son Simple Python

Cada nodo es simplemente una función Python que:
1. Recibe el estado actual
2. Hace algo con él
3. Retorna las actualizaciones

## Código Completo y Ejecutable

```python
"""
Nodos como Funciones en LangGraph
=================================
Diferentes tipos de nodos y patrones.
"""

from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, START, END
import operator
import random


class TaskState(TypedDict):
    """Estado para un flujo de procesamiento de tareas."""
    task: str
    steps: Annotated[list[str], operator.add]
    status: str
    result: str | None


# === TIPOS DE NODOS ===

# 1. Nodo simple que modifica el estado
def validate_task(state: TaskState) -> dict:
    """Valida que la tarea sea válida."""
    task = state["task"]
    
    if not task or len(task) < 3:
        return {
            "steps": ["❌ Validación fallida: tarea muy corta"],
            "status": "invalid"
        }
    
    return {
        "steps": ["✅ Tarea validada correctamente"],
        "status": "validated"
    }


# 2. Nodo que hace "trabajo" (simulado)
def process_task(state: TaskState) -> dict:
    """Procesa la tarea."""
    task = state["task"]
    
    # Simular procesamiento
    processed = task.upper()
    
    return {
        "steps": [f"⚙️ Procesando: {task} → {processed}"],
        "status": "processed",
        "result": processed
    }


# 3. Nodo con lógica condicional interna
def analyze_result(state: TaskState) -> dict:
    """Analiza el resultado y decide calidad."""
    result = state.get("result", "")
    
    # Lógica de análisis
    if len(result) > 20:
        quality = "excellent"
        msg = "🌟 Resultado excelente (largo)"
    elif len(result) > 10:
        quality = "good"
        msg = "👍 Resultado bueno (medio)"
    else:
        quality = "basic"
        msg = "📝 Resultado básico (corto)"
    
    return {
        "steps": [msg],
        "status": quality
    }


# 4. Nodo que puede fallar (manejo de errores)
def risky_operation(state: TaskState) -> dict:
    """Operación que podría fallar."""
    try:
        # Simular operación riesgosa
        if random.random() < 0.3:  # 30% probabilidad de "error"
            raise ValueError("Error simulado")
        
        return {
            "steps": ["🎲 Operación riesgosa exitosa"],
            "status": "success"
        }
    except Exception as e:
        return {
            "steps": [f"⚠️ Error manejado: {e}"],
            "status": "error_handled"
        }


# 5. Nodo final que resume
def summarize(state: TaskState) -> dict:
    """Resume todo el proceso."""
    step_count = len(state["steps"])
    final_status = state["status"]
    
    summary = f"📋 Resumen: {step_count} pasos, estado final: {final_status}"
    
    return {
        "steps": [summary, "🏁 Proceso completado"]
    }


# === CONSTRUIR GRAFO ===

def build_task_graph():
    graph = StateGraph(TaskState)
    
    graph.add_node("validate", validate_task)
    graph.add_node("process", process_task)
    graph.add_node("analyze", analyze_result)
    graph.add_node("risky", risky_operation)
    graph.add_node("summarize", summarize)
    
    graph.add_edge(START, "validate")
    graph.add_edge("validate", "process")
    graph.add_edge("process", "analyze")
    graph.add_edge("analyze", "risky")
    graph.add_edge("risky", "summarize")
    graph.add_edge("summarize", END)
    
    return graph.compile()


# === EJECUTAR ===

if __name__ == "__main__":
    app = build_task_graph()
    
    initial_state = {
        "task": "Aprender LangGraph",
        "steps": [],
        "status": "pending",
        "result": None
    }
    
    print("=== Ejecutando Pipeline de Tareas ===\n")
    
    result = app.invoke(initial_state)
    
    print("Pasos ejecutados:")
    for step in result["steps"]:
        print(f"  {step}")
    
    print(f"\nResultado: {result['result']}")
    print(f"Estado final: {result['status']}")
```

## Salida Esperada

```
=== Ejecutando Pipeline de Tareas ===

Pasos ejecutados:
  ✅ Tarea validada correctamente
  ⚙️ Procesando: Aprender LangGraph → APRENDER LANGGRAPH
  👍 Resultado bueno (medio)
  🎲 Operación riesgosa exitosa
  📋 Resumen: 4 pasos, estado final: success
  🏁 Proceso completado

Resultado: APRENDER LANGGRAPH
Estado final: success
```

## Patrones de Nodos

### Nodo de Lectura
```python
def read_only(state: State) -> dict:
    data = state["data"]
    # Solo lee, no modifica
    print(f"Data: {data}")
    return {}  # Retorno vacío OK
```

### Nodo de Transformación
```python
def transform(state: State) -> dict:
    return {"data": state["data"].upper()}
```

### Nodo de Acumulación
```python
def accumulate(state: State) -> dict:
    return {"items": [new_item]}  # Se suma a la lista
```

### Nodo Async
```python
async def async_node(state: State) -> dict:
    result = await some_async_operation()
    return {"result": result}
```

---

[← Anterior](03_estados_y_typeddict.md) | [Siguiente: 05 - Edges y Flujo →](05_edges_y_flujo.md)
