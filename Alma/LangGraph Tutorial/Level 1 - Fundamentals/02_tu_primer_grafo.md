# 02 - Tu Primer Grafo

## Código Completo y Ejecutable

```python
"""
Tu Primer Grafo en LangGraph
============================
Un grafo simple que saluda y despide.
"""

from typing import TypedDict
from langgraph.graph import StateGraph, START, END


# 1. DEFINIR EL ESTADO
class State(TypedDict):
    """Estado que fluye por el grafo."""
    messages: list[str]
    user_name: str


# 2. DEFINIR LOS NODOS (funciones)
def greet(state: State) -> dict:
    """Nodo que saluda al usuario."""
    name = state["user_name"]
    greeting = f"¡Hola, {name}! Bienvenido al grafo."
    return {"messages": [greeting]}


def process(state: State) -> dict:
    """Nodo que procesa algo."""
    processing_msg = "Procesando tu solicitud..."
    return {"messages": [processing_msg]}


def farewell(state: State) -> dict:
    """Nodo que se despide."""
    name = state["user_name"]
    goodbye = f"¡Hasta pronto, {name}!"
    return {"messages": [goodbye]}


# 3. CONSTRUIR EL GRAFO
def build_graph():
    """Construye y retorna el grafo compilado."""
    
    # Crear el StateGraph con nuestro tipo de estado
    graph = StateGraph(State)
    
    # Agregar nodos
    graph.add_node("greet", greet)
    graph.add_node("process", process)
    graph.add_node("farewell", farewell)
    
    # Agregar edges (flujo)
    graph.add_edge(START, "greet")      # Inicio → Saludar
    graph.add_edge("greet", "process")  # Saludar → Procesar
    graph.add_edge("process", "farewell")  # Procesar → Despedir
    graph.add_edge("farewell", END)     # Despedir → Fin
    
    # Compilar el grafo
    return graph.compile()


# 4. EJECUTAR
if __name__ == "__main__":
    # Construir
    app = build_graph()
    
    # Estado inicial
    initial_state = {
        "messages": [],
        "user_name": "Fausto"
    }
    
    # Ejecutar el grafo
    print("=== Ejecutando el grafo ===\n")
    
    result = app.invoke(initial_state)
    
    # Ver resultados
    print("Mensajes generados:")
    for msg in result["messages"]:
        print(f"  → {msg}")
    
    print("\n=== Grafo completado ===")
```

## Salida Esperada

```
=== Ejecutando el grafo ===

Mensajes generados:
  → ¡Hola, Fausto! Bienvenido al grafo.
  → Procesando tu solicitud...
  → ¡Hasta pronto, Fausto!

=== Grafo completado ===
```

## Anatomía del Código

### 1. El Estado (`State`)
```python
class State(TypedDict):
    messages: list[str]  # Lista que ACUMULA mensajes
    user_name: str       # Dato inmutable del usuario
```

**⚠️ Importante**: Por defecto, los campos tipo `list` se **reemplazan**. Para acumular, necesitas `Annotated` con `operator.add` (lo veremos después).

### 2. Los Nodos
Cada nodo es una función que:
- Recibe el estado actual
- Retorna un diccionario con las actualizaciones

```python
def greet(state: State) -> dict:
    # Lee del estado
    name = state["user_name"]
    # Retorna SOLO lo que cambia
    return {"messages": [greeting]}
```

### 3. El Grafo
```python
graph = StateGraph(State)      # Crear con tipo de estado
graph.add_node("nombre", fn)   # Agregar nodo
graph.add_edge("a", "b")       # Conectar nodos
compiled = graph.compile()     # Compilar para ejecutar
```

### 4. La Ejecución
```python
result = app.invoke(initial_state)
```

## Ejercicio

Modifica el código para agregar un cuarto nodo `"confirm"` que pregunte "¿Deseas continuar?" entre `process` y `farewell`.

---

[← Anterior](01_que_es_langgraph.md) | [Siguiente: 03 - Estados y TypedDict →](03_estados_y_typeddict.md)
