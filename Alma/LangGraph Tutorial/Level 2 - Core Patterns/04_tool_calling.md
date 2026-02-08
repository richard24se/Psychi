# 04 - Tool Calling

## Agentes con Herramientas

Las herramientas (tools) permiten a los agentes interactuar con el mundo: buscar, calcular, APIs, etc.

## Código Completo y Ejecutable

```python
"""
Tool Calling en LangGraph
=========================
Agente que usa herramientas para resolver tareas.
"""

from typing import TypedDict, Annotated, Literal
from langgraph.graph import StateGraph, START, END
import operator
import json


# === DEFINIR HERRAMIENTAS ===

def calculator(expression: str) -> str:
    """Calcula expresiones matemáticas."""
    try:
        # ⚠️ En producción, usar un evaluador seguro
        result = eval(expression)
        return f"Resultado: {result}"
    except Exception as e:
        return f"Error: {e}"


def get_weather(city: str) -> str:
    """Obtiene el clima de una ciudad (simulado)."""
    weather_data = {
        "madrid": "☀️ Soleado, 25°C",
        "london": "🌧️ Lluvioso, 15°C",
        "tokyo": "⛅ Parcialmente nublado, 22°C",
        "new york": "🌤️ Despejado, 20°C"
    }
    return weather_data.get(city.lower(), "🌍 Ciudad no encontrada")


def search_database(query: str) -> str:
    """Busca en una base de datos simulada."""
    database = {
        "productos": "Tenemos 150 productos en catálogo",
        "usuarios": "Hay 5,000 usuarios registrados",
        "ventas": "Ventas del mes: $50,000"
    }
    for key, value in database.items():
        if key in query.lower():
            return value
    return "No se encontraron resultados"


# Registro de herramientas
TOOLS = {
    "calculator": calculator,
    "weather": get_weather,
    "database": search_database
}


# === ESTADO ===

class ToolAgentState(TypedDict):
    """Estado del agente con herramientas."""
    user_query: str
    tool_calls: Annotated[list[dict], operator.add]
    tool_results: Annotated[list[str], operator.add]
    final_response: str
    steps: Annotated[list[str], operator.add]


# === NODOS ===

def plan_tools(state: ToolAgentState) -> dict:
    """Decide qué herramientas usar basado en la query."""
    query = state["user_query"].lower()
    
    tool_calls = []
    
    # Lógica de planificación (en producción, un LLM haría esto)
    if any(word in query for word in ["calcula", "suma", "resta", "multiplica"]):
        # Extraer la expresión
        expr = query.split("calcula")[-1].strip() if "calcula" in query else "1+1"
        tool_calls.append({"tool": "calculator", "args": {"expression": expr}})
    
    if any(word in query for word in ["clima", "tiempo", "weather"]):
        # Extraer ciudad
        for city in ["madrid", "london", "tokyo", "new york"]:
            if city in query:
                tool_calls.append({"tool": "weather", "args": {"city": city}})
                break
    
    if any(word in query for word in ["productos", "usuarios", "ventas", "busca"]):
        tool_calls.append({"tool": "database", "args": {"query": query}})
    
    if not tool_calls:
        tool_calls.append({"tool": "none", "args": {}})
    
    return {
        "tool_calls": tool_calls,
        "steps": [f"📋 Planificadas {len(tool_calls)} herramientas"]
    }


def execute_tools(state: ToolAgentState) -> dict:
    """Ejecuta las herramientas planificadas."""
    results = []
    
    for call in state["tool_calls"]:
        tool_name = call["tool"]
        args = call["args"]
        
        if tool_name == "none":
            results.append("No se requieren herramientas")
            continue
        
        tool_fn = TOOLS.get(tool_name)
        if tool_fn:
            # Ejecutar la herramienta
            result = tool_fn(**args)
            results.append(f"[{tool_name}] {result}")
    
    return {
        "tool_results": results,
        "steps": [f"🔧 Ejecutadas {len(results)} herramientas"]
    }


def generate_response(state: ToolAgentState) -> dict:
    """Genera la respuesta final basada en los resultados."""
    query = state["user_query"]
    results = state["tool_results"]
    
    # Combinar resultados
    combined = "\n".join(results) if results else "No hay resultados"
    
    response = f"Respuesta a '{query}':\n{combined}"
    
    return {
        "final_response": response,
        "steps": ["💬 Respuesta generada"]
    }


# === CONSTRUIR GRAFO ===

def build_tool_agent():
    graph = StateGraph(ToolAgentState)
    
    graph.add_node("plan", plan_tools)
    graph.add_node("execute", execute_tools)
    graph.add_node("respond", generate_response)
    
    graph.add_edge(START, "plan")
    graph.add_edge("plan", "execute")
    graph.add_edge("execute", "respond")
    graph.add_edge("respond", END)
    
    return graph.compile()


# === EJECUTAR ===

if __name__ == "__main__":
    app = build_tool_agent()
    
    test_queries = [
        "Calcula 25 * 4 + 100",
        "¿Cuál es el clima en Tokyo?",
        "Busca información sobre ventas",
        "¿Cuántos productos tenemos?"
    ]
    
    print("=== Agente con Herramientas ===\n")
    
    for query in test_queries:
        initial_state = {
            "user_query": query,
            "tool_calls": [],
            "tool_results": [],
            "final_response": "",
            "steps": []
        }
        
        result = app.invoke(initial_state)
        
        print(f"Query: {query}")
        print(f"Pasos: {' → '.join(result['steps'])}")
        print(f"Respuesta:\n{result['final_response']}")
        print("-" * 50)
```

## Salida Esperada

```
=== Agente con Herramientas ===

Query: Calcula 25 * 4 + 100
Pasos: 📋 Planificadas 1 herramientas → 🔧 Ejecutadas 1 herramientas → 💬 Respuesta generada
Respuesta:
Respuesta a 'Calcula 25 * 4 + 100':
[calculator] Resultado: 200
--------------------------------------------------
Query: ¿Cuál es el clima en Tokyo?
Pasos: 📋 Planificadas 1 herramientas → 🔧 Ejecutadas 1 herramientas → 💬 Respuesta generada
Respuesta:
Respuesta a '¿Cuál es el clima en Tokyo?':
[weather] ⛅ Parcialmente nublado, 22°C
--------------------------------------------------
```

## Con LangChain Tools

```python
from langchain_core.tools import tool

@tool
def multiply(a: int, b: int) -> int:
    """Multiplica dos números."""
    return a * b

@tool
def get_stock_price(symbol: str) -> str:
    """Obtiene el precio de una acción."""
    prices = {"AAPL": 150.0, "GOOGL": 140.0}
    return f"${prices.get(symbol, 0)}"

# Usar con un LLM
from langchain_openai import ChatOpenAI
llm = ChatOpenAI(model="gpt-4o-mini")
llm_with_tools = llm.bind_tools([multiply, get_stock_price])
```

---

[← Anterior](03_human_in_the_loop.md) | [Siguiente: 05 - ReAct Pattern →](05_react_pattern.md)
