# 03 - Estados y TypedDict

## El Estado es el Corazón del Grafo

El estado fluye por todos los nodos. Cada nodo puede leer y actualizar el estado.

## Código Completo y Ejecutable

```python
"""
Estados Avanzados en LangGraph
==============================
Aprende a definir estados tipados con reducers.
"""

from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, START, END
import operator


# === ESTADO CON REDUCERS ===

class ConversationState(TypedDict):
    """
    Estado de una conversación.
    
    Annotated + operator.add = los mensajes se ACUMULAN
    en lugar de reemplazarse.
    """
    # Este campo ACUMULA valores (reducer = add)
    messages: Annotated[list[str], operator.add]
    
    # Este campo se REEMPLAZA (comportamiento default)
    current_speaker: str
    
    # Contadores que se pueden incrementar
    message_count: Annotated[int, operator.add]
    
    # Metadata que se reemplaza
    topic: str


# === NODOS ===

def user_speaks(state: ConversationState) -> dict:
    """Simula al usuario hablando."""
    return {
        "messages": ["Usuario: ¡Hola! ¿Cómo estás?"],
        "current_speaker": "user",
        "message_count": 1,
        "topic": "saludo"
    }


def assistant_responds(state: ConversationState) -> dict:
    """Simula al asistente respondiendo."""
    return {
        "messages": ["Asistente: ¡Muy bien! ¿En qué puedo ayudarte?"],
        "current_speaker": "assistant",
        "message_count": 1
        # No incluimos 'topic' - mantiene el valor anterior
    }


def user_asks(state: ConversationState) -> dict:
    """El usuario hace una pregunta."""
    return {
        "messages": ["Usuario: Quiero saber sobre LangGraph"],
        "current_speaker": "user",
        "message_count": 1,
        "topic": "langgraph"  # Cambiamos el tema
    }


def assistant_explains(state: ConversationState) -> dict:
    """El asistente explica."""
    topic = state["topic"]
    return {
        "messages": [f"Asistente: Claro, {topic} es un framework para crear agentes."],
        "current_speaker": "assistant",
        "message_count": 1
    }


# === GRAFO ===

def build_conversation_graph():
    graph = StateGraph(ConversationState)
    
    # Agregar nodos
    graph.add_node("user_speaks", user_speaks)
    graph.add_node("assistant_responds", assistant_responds)
    graph.add_node("user_asks", user_asks)
    graph.add_node("assistant_explains", assistant_explains)
    
    # Flujo lineal
    graph.add_edge(START, "user_speaks")
    graph.add_edge("user_speaks", "assistant_responds")
    graph.add_edge("assistant_responds", "user_asks")
    graph.add_edge("user_asks", "assistant_explains")
    graph.add_edge("assistant_explains", END)
    
    return graph.compile()


# === EJECUTAR ===

if __name__ == "__main__":
    app = build_conversation_graph()
    
    # Estado inicial vacío (los reducers manejan las listas vacías)
    initial_state = {
        "messages": [],
        "current_speaker": "",
        "message_count": 0,
        "topic": ""
    }
    
    result = app.invoke(initial_state)
    
    print("=== Conversación ===\n")
    for msg in result["messages"]:
        print(msg)
    
    print(f"\n=== Estadísticas ===")
    print(f"Total de mensajes: {result['message_count']}")
    print(f"Último speaker: {result['current_speaker']}")
    print(f"Tema actual: {result['topic']}")
```

## Salida Esperada

```
=== Conversación ===

Usuario: ¡Hola! ¿Cómo estás?
Asistente: ¡Muy bien! ¿En qué puedo ayudarte?
Usuario: Quiero saber sobre LangGraph
Asistente: Claro, langgraph es un framework para crear agentes.

=== Estadísticas ===
Total de mensajes: 4
Último speaker: assistant
Tema actual: langgraph
```

## Entendiendo los Reducers

### Sin Reducer (Default)
```python
class State(TypedDict):
    value: str  # Cada update REEMPLAZA el valor
```

### Con Reducer `operator.add`
```python
class State(TypedDict):
    # Para listas: extiende la lista
    items: Annotated[list[str], operator.add]
    
    # Para números: suma
    count: Annotated[int, operator.add]
```

### Reducer Personalizado
```python
def keep_last_n(existing: list, new: list, n: int = 10) -> list:
    """Mantiene solo los últimos N elementos."""
    return (existing + new)[-n:]

class State(TypedDict):
    recent: Annotated[list[str], lambda a, b: keep_last_n(a, b, 5)]
```

## Mejores Prácticas

1. **Usa TypedDict** para tipado estático
2. **Annotated + operator.add** para acumular listas/contadores
3. **No incluyas campos** en el return si no cambian
4. **Inicializa el estado** con valores válidos

---

[← Anterior](02_tu_primer_grafo.md) | [Siguiente: 04 - Nodos como Funciones →](04_nodos_como_funciones.md)
