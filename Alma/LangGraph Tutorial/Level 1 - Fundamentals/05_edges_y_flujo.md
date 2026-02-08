# 05 - Edges y Flujo de Control

## Edges: Conectando Nodos

Los edges definen cómo fluye la ejecución entre nodos.

## Código Completo y Ejecutable

```python
"""
Edges y Flujo de Control en LangGraph
=====================================
Edges normales vs condicionales.
"""

from typing import TypedDict, Annotated, Literal
from langgraph.graph import StateGraph, START, END
import operator


class RouterState(TypedDict):
    """Estado para el router."""
    query: str
    query_type: str
    response: str
    steps: Annotated[list[str], operator.add]


# === NODOS ===

def classify_query(state: RouterState) -> dict:
    """Clasifica el tipo de query."""
    query = state["query"].lower()
    
    if any(word in query for word in ["precio", "costo", "cuánto"]):
        qtype = "pricing"
    elif any(word in query for word in ["ayuda", "problema", "error"]):
        qtype = "support"
    elif any(word in query for word in ["hola", "buenos", "qué tal"]):
        qtype = "greeting"
    else:
        qtype = "general"
    
    return {
        "query_type": qtype,
        "steps": [f"📊 Query clasificada como: {qtype}"]
    }


def handle_pricing(state: RouterState) -> dict:
    """Maneja consultas de precios."""
    return {
        "response": "💰 Nuestros planes empiezan en $29/mes.",
        "steps": ["💰 Procesando consulta de precios"]
    }


def handle_support(state: RouterState) -> dict:
    """Maneja consultas de soporte."""
    return {
        "response": "🔧 Un agente de soporte te contactará pronto.",
        "steps": ["🔧 Derivando a soporte técnico"]
    }


def handle_greeting(state: RouterState) -> dict:
    """Maneja saludos."""
    return {
        "response": "👋 ¡Hola! ¿En qué puedo ayudarte hoy?",
        "steps": ["👋 Respondiendo saludo"]
    }


def handle_general(state: RouterState) -> dict:
    """Maneja consultas generales."""
    return {
        "response": "📚 Gracias por tu consulta. Te responderemos pronto.",
        "steps": ["📚 Procesando consulta general"]
    }


def finalize(state: RouterState) -> dict:
    """Finaliza la conversación."""
    return {
        "steps": ["✅ Respuesta enviada al usuario"]
    }


# === FUNCIÓN DE ROUTING ===

def route_query(state: RouterState) -> Literal["pricing", "support", "greeting", "general"]:
    """
    Determina a qué nodo ir basado en el tipo de query.
    
    IMPORTANTE: Retorna el NOMBRE del nodo destino.
    """
    query_type = state["query_type"]
    
    # Mapeo de tipo a nombre de nodo
    routes = {
        "pricing": "pricing",
        "support": "support",
        "greeting": "greeting",
        "general": "general"
    }
    
    return routes.get(query_type, "general")


# === CONSTRUIR GRAFO ===

def build_router_graph():
    graph = StateGraph(RouterState)
    
    # Agregar nodos
    graph.add_node("classify", classify_query)
    graph.add_node("pricing", handle_pricing)
    graph.add_node("support", handle_support)
    graph.add_node("greeting", handle_greeting)
    graph.add_node("general", handle_general)
    graph.add_node("finalize", finalize)
    
    # Edge normal: START → classify
    graph.add_edge(START, "classify")
    
    # ⭐ EDGE CONDICIONAL: classify → {pricing, support, greeting, general}
    graph.add_conditional_edges(
        source="classify",           # Desde qué nodo
        path=route_query,            # Función que decide
        path_map={                   # Mapeo de retorno → nodo
            "pricing": "pricing",
            "support": "support",
            "greeting": "greeting",
            "general": "general"
        }
    )
    
    # Todos los handlers van a finalize
    graph.add_edge("pricing", "finalize")
    graph.add_edge("support", "finalize")
    graph.add_edge("greeting", "finalize")
    graph.add_edge("general", "finalize")
    
    # finalize → END
    graph.add_edge("finalize", END)
    
    return graph.compile()


# === EJECUTAR ===

if __name__ == "__main__":
    app = build_router_graph()
    
    # Probar diferentes queries
    test_queries = [
        "¿Cuánto cuesta el plan premium?",
        "Tengo un problema con mi cuenta",
        "Hola, buenos días",
        "Quiero más información sobre el producto"
    ]
    
    print("=== Router de Queries ===\n")
    
    for query in test_queries:
        initial_state = {
            "query": query,
            "query_type": "",
            "response": "",
            "steps": []
        }
        
        result = app.invoke(initial_state)
        
        print(f"Query: \"{query}\"")
        print(f"Tipo: {result['query_type']}")
        print(f"Respuesta: {result['response']}")
        print(f"Pasos: {' → '.join(result['steps'])}")
        print("-" * 50)
```

## Salida Esperada

```
=== Router de Queries ===

Query: "¿Cuánto cuesta el plan premium?"
Tipo: pricing
Respuesta: 💰 Nuestros planes empiezan en $29/mes.
Pasos: 📊 Query clasificada como: pricing → 💰 Procesando consulta de precios → ✅ Respuesta enviada al usuario
--------------------------------------------------
Query: "Tengo un problema con mi cuenta"
Tipo: support
Respuesta: 🔧 Un agente de soporte te contactará pronto.
Pasos: 📊 Query clasificada como: support → 🔧 Derivando a soporte técnico → ✅ Respuesta enviada al usuario
--------------------------------------------------
...
```

## Tipos de Edges

### Edge Normal
```python
graph.add_edge("node_a", "node_b")  # Siempre va de A a B
```

### Edge Condicional
```python
def router(state: State) -> Literal["option_a", "option_b"]:
    if state["condition"]:
        return "option_a"
    return "option_b"

graph.add_conditional_edges(
    source="decision_node",
    path=router,
    path_map={
        "option_a": "node_a",
        "option_b": "node_b",
    }
)
```

### Edge a END
```python
graph.add_edge("last_node", END)
```

## Visualización del Grafo

```
                    ┌─────────────┐
                    │   START     │
                    └──────┬──────┘
                           ▼
                    ┌─────────────┐
                    │  classify   │
                    └──────┬──────┘
                           ▼
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌─────────┐  ┌─────────┐  ┌─────────┐
        │ pricing │  │ support │  │ general │
        └────┬────┘  └────┬────┘  └────┬────┘
              └────────────┼────────────┘
                           ▼
                    ┌─────────────┐
                    │  finalize   │
                    └──────┬──────┘
                           ▼
                    ┌─────────────┐
                    │    END      │
                    └─────────────┘
```

---

**🎉 ¡Nivel 1 Completado!**

Has aprendido los fundamentos de LangGraph. En el Nivel 2, aprenderás patrones más avanzados como ciclos, checkpointing y human-in-the-loop.

[← Anterior](04_nodos_como_funciones.md) | [Siguiente Nivel: Level 2 →](../Level%202%20-%20Core%20Patterns/README.md)
