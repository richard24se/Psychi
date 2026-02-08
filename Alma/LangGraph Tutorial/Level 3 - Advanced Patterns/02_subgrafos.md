# 02 - Subgrafos

## Composición Modular

Los subgrafos permiten encapsular lógica compleja y reutilizarla.

## Código Completo y Ejecutable

```python
"""
Subgrafos en LangGraph
======================
Componer grafos dentro de grafos.
"""

from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, START, END
import operator


# === ESTADO DEL SUBGRAFO ===

class ValidationState(TypedDict):
    """Estado para el subgrafo de validación."""
    data: str
    is_valid: bool
    errors: Annotated[list[str], operator.add]


# === SUBGRAFO: Validación ===

def check_empty(state: ValidationState) -> dict:
    """Verifica que no esté vacío."""
    if not state["data"] or not state["data"].strip():
        return {
            "is_valid": False,
            "errors": ["❌ El campo no puede estar vacío"]
        }
    return {"errors": ["✅ No está vacío"]}


def check_length(state: ValidationState) -> dict:
    """Verifica la longitud."""
    if len(state["data"]) < 5:
        return {
            "is_valid": False,
            "errors": ["❌ Debe tener al menos 5 caracteres"]
        }
    return {"errors": ["✅ Longitud válida"]}


def check_format(state: ValidationState) -> dict:
    """Verifica el formato."""
    if not state["data"].replace(" ", "").isalnum():
        return {
            "is_valid": False,
            "errors": ["❌ Solo caracteres alfanuméricos permitidos"]
        }
    return {"is_valid": True, "errors": ["✅ Formato válido"]}


def build_validation_subgraph():
    """Construye el subgrafo de validación."""
    graph = StateGraph(ValidationState)
    
    graph.add_node("check_empty", check_empty)
    graph.add_node("check_length", check_length)
    graph.add_node("check_format", check_format)
    
    graph.add_edge(START, "check_empty")
    graph.add_edge("check_empty", "check_length")
    graph.add_edge("check_length", "check_format")
    graph.add_edge("check_format", END)
    
    return graph.compile()


# === ESTADO DEL GRAFO PRINCIPAL ===

class MainState(TypedDict):
    """Estado del grafo principal."""
    username: str
    email: str
    username_valid: bool
    email_valid: bool
    validation_details: Annotated[list[str], operator.add]
    final_status: str


# === NODOS DEL GRAFO PRINCIPAL ===

def validate_username(state: MainState) -> dict:
    """Valida el username usando el subgrafo."""
    validation_graph = build_validation_subgraph()
    
    validation_state = {
        "data": state["username"],
        "is_valid": True,
        "errors": []
    }
    
    result = validation_graph.invoke(validation_state)
    
    return {
        "username_valid": result["is_valid"],
        "validation_details": [f"[Username] {e}" for e in result["errors"]]
    }


def validate_email(state: MainState) -> dict:
    """Valida el email (simple, sin subgrafo por variedad)."""
    email = state["email"]
    is_valid = "@" in email and "." in email
    
    errors = []
    if "@" not in email:
        errors.append("❌ Falta @")
    if "." not in email:
        errors.append("❌ Falta dominio")
    if is_valid:
        errors.append("✅ Email válido")
    
    return {
        "email_valid": is_valid,
        "validation_details": [f"[Email] {e}" for e in errors]
    }


def finalize_validation(state: MainState) -> dict:
    """Determina el estado final."""
    all_valid = state["username_valid"] and state["email_valid"]
    
    status = "✅ Todo válido" if all_valid else "❌ Hay errores"
    
    return {
        "final_status": status,
        "validation_details": [f"[Final] {status}"]
    }


# === GRAFO PRINCIPAL ===

def build_main_graph():
    """Construye el grafo principal que usa subgrafos."""
    graph = StateGraph(MainState)
    
    graph.add_node("validate_username", validate_username)
    graph.add_node("validate_email", validate_email)
    graph.add_node("finalize", finalize_validation)
    
    graph.add_edge(START, "validate_username")
    graph.add_edge("validate_username", "validate_email")
    graph.add_edge("validate_email", "finalize")
    graph.add_edge("finalize", END)
    
    return graph.compile()


# === EJECUTAR ===

if __name__ == "__main__":
    app = build_main_graph()
    
    test_cases = [
        {"username": "fausto123", "email": "fausto@email.com"},
        {"username": "ab", "email": "invalid"},
        {"username": "", "email": "test@domain.org"},
    ]
    
    print("=== Validación con Subgrafos ===\n")
    
    for i, test in enumerate(test_cases):
        initial_state = {
            "username": test["username"],
            "email": test["email"],
            "username_valid": True,
            "email_valid": True,
            "validation_details": [],
            "final_status": ""
        }
        
        result = app.invoke(initial_state)
        
        print(f"--- Caso {i + 1} ---")
        print(f"Username: '{test['username']}', Email: '{test['email']}'")
        for detail in result["validation_details"]:
            print(f"  {detail}")
        print(f"Estado: {result['final_status']}")
        print()
```

## Salida Esperada

```
=== Validación con Subgrafos ===

--- Caso 1 ---
Username: 'fausto123', Email: 'fausto@email.com'
  [Username] ✅ No está vacío
  [Username] ✅ Longitud válida
  [Username] ✅ Formato válido
  [Email] ✅ Email válido
  [Final] ✅ Todo válido
Estado: ✅ Todo válido

--- Caso 2 ---
Username: 'ab', Email: 'invalid'
  [Username] ✅ No está vacío
  [Username] ❌ Debe tener al menos 5 caracteres
  [Username] ✅ Formato válido
  [Email] ❌ Falta @
  [Email] ❌ Falta dominio
  [Final] ❌ Hay errores
Estado: ❌ Hay errores
```

## Añadir Subgrafo como Nodo Directamente

```python
from langgraph.graph import StateGraph

# Subgrafo
subgraph = build_validation_subgraph()

# Grafo principal
main = StateGraph(MainState)

# Añadir subgrafo como nodo
main.add_node("validation", subgraph)  # ⚠️ Requiere estados compatibles
```

---

[← Anterior](01_multi_agentes.md) | [Siguiente: 03 - Streaming →](03_streaming.md)
