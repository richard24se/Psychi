# 04 - Manejo de Errores

## Grafos Robustos

Los agentes de producción necesitan manejar errores gracefully.

## Código Completo y Ejecutable

```python
"""
Manejo de Errores en LangGraph
==============================
Retry, fallback y error handling.
"""

from typing import TypedDict, Annotated, Literal
from langgraph.graph import StateGraph, START, END
import operator
import random


class ErrorHandlingState(TypedDict):
    """Estado con manejo de errores."""
    input_data: str
    result: str
    error_count: int
    max_retries: int
    errors: Annotated[list[str], operator.add]
    status: str


# === NODOS ===

def risky_operation(state: ErrorHandlingState) -> dict:
    """Operación que puede fallar."""
    error_count = state.get("error_count", 0)
    
    # Simular fallo aleatorio (50% de probabilidad)
    if random.random() < 0.5:
        return {
            "error_count": error_count + 1,
            "errors": [f"⚠️ Error #{error_count + 1}: Operación falló"],
            "status": "error"
        }
    
    return {
        "result": f"✅ Éxito! Procesado: {state['input_data'].upper()}",
        "status": "success"
    }


def handle_error(state: ErrorHandlingState) -> dict:
    """Maneja el error y prepara para retry."""
    return {
        "errors": ["🔄 Preparando retry..."],
        "status": "retrying"
    }


def fallback_operation(state: ErrorHandlingState) -> dict:
    """Operación de respaldo cuando se agotan los retries."""
    return {
        "result": "📦 Resultado de fallback (operación simplificada)",
        "errors": ["🛡️ Usando operación de fallback"],
        "status": "fallback"
    }


def finalize(state: ErrorHandlingState) -> dict:
    """Finaliza el proceso."""
    status = state["status"]
    if status == "success":
        return {"errors": ["🏁 Completado exitosamente"]}
    elif status == "fallback":
        return {"errors": ["🏁 Completado con fallback"]}
    else:
        return {"errors": ["🏁 Completado con errores"]}


# === ROUTING ===

def check_result(state: ErrorHandlingState) -> Literal["success", "retry", "fallback"]:
    """Decide el siguiente paso basado en el resultado."""
    status = state.get("status", "")
    error_count = state.get("error_count", 0)
    max_retries = state.get("max_retries", 3)
    
    if status == "success":
        return "success"
    elif error_count >= max_retries:
        return "fallback"
    else:
        return "retry"


# === GRAFO ===

def build_error_handling_graph():
    graph = StateGraph(ErrorHandlingState)
    
    graph.add_node("risky", risky_operation)
    graph.add_node("handle_error", handle_error)
    graph.add_node("fallback", fallback_operation)
    graph.add_node("finalize", finalize)
    
    graph.add_edge(START, "risky")
    
    # Routing condicional después de operación riesgosa
    graph.add_conditional_edges(
        source="risky",
        path=check_result,
        path_map={
            "success": "finalize",
            "retry": "handle_error",
            "fallback": "fallback"
        }
    )
    
    # El handler de error vuelve a intentar
    graph.add_edge("handle_error", "risky")
    
    # Fallback va a finalizar
    graph.add_edge("fallback", "finalize")
    
    graph.add_edge("finalize", END)
    
    return graph.compile()


# === EJECUTAR ===

if __name__ == "__main__":
    app = build_error_handling_graph()
    
    print("=== Manejo de Errores Demo ===\n")
    
    for i in range(3):
        random.seed(i * 10)  # Para reproducibilidad variada
        
        initial_state = {
            "input_data": f"test_data_{i}",
            "result": "",
            "error_count": 0,
            "max_retries": 3,
            "errors": [],
            "status": ""
        }
        
        result = app.invoke(initial_state)
        
        print(f"--- Ejecución {i + 1} ---")
        print(f"Input: {initial_state['input_data']}")
        for error in result["errors"]:
            print(f"  {error}")
        print(f"Resultado: {result['result']}")
        print(f"Status: {result['status']}")
        print()
```

## Salida Esperada (Varía por Random)

```
=== Manejo de Errores Demo ===

--- Ejecución 1 ---
Input: test_data_0
  ⚠️ Error #1: Operación falló
  🔄 Preparando retry...
  ✅ Éxito! Procesado: TEST_DATA_0
  🏁 Completado exitosamente
Resultado: ✅ Éxito! Procesado: TEST_DATA_0
Status: success

--- Ejecución 2 ---
Input: test_data_1
  ⚠️ Error #1: Operación falló
  🔄 Preparando retry...
  ⚠️ Error #2: Operación falló
  🔄 Preparando retry...
  ⚠️ Error #3: Operación falló
  🛡️ Usando operación de fallback
  🏁 Completado con fallback
Resultado: 📦 Resultado de fallback (operación simplificada)
Status: fallback
```

## Patrón con Try/Except en Nodos

```python
def safe_node(state: State) -> dict:
    try:
        result = risky_function()
        return {"result": result, "status": "success"}
    except SpecificError as e:
        return {"errors": [str(e)], "status": "specific_error"}
    except Exception as e:
        return {"errors": [f"Unexpected: {e}"], "status": "error"}
```

---

[← Anterior](03_streaming.md) | [Siguiente: 05 - Parallel Execution →](05_parallel_execution.md)
