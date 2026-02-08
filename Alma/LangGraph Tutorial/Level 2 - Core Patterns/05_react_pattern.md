# 05 - ReAct Pattern

## Reason + Act = ReAct

El patrón ReAct combina razonamiento y acción en un loop: Piensa → Actúa → Observa → Repite.

## Código Completo y Ejecutable

```python
"""
Patrón ReAct en LangGraph
=========================
El agente más común: razona, actúa, observa, repite.
"""

from typing import TypedDict, Annotated, Literal
from langgraph.graph import StateGraph, START, END
import operator


# === HERRAMIENTAS SIMULADAS ===

def search_web(query: str) -> str:
    """Busca en la web."""
    results = {
        "python": "Python es un lenguaje de programación interpretado",
        "langgraph": "LangGraph es un framework para crear agentes con grafos",
        "react": "ReAct combina razonamiento y acción"
    }
    for key, value in results.items():
        if key in query.lower():
            return value
    return "No se encontró información"


def calculate(expr: str) -> str:
    """Calcula expresiones."""
    try:
        return str(eval(expr))
    except:
        return "Error en cálculo"


TOOLS = {"search": search_web, "calculate": calculate}


# === ESTADO ===

class ReActState(TypedDict):
    """Estado del agente ReAct."""
    goal: str
    thoughts: Annotated[list[str], operator.add]
    actions: Annotated[list[dict], operator.add]
    observations: Annotated[list[str], operator.add]
    iteration: int
    max_iterations: int
    final_answer: str
    status: str


# === NODOS ===

def think(state: ReActState) -> dict:
    """El agente razona sobre qué hacer."""
    goal = state["goal"]
    observations = state.get("observations", [])
    iteration = state["iteration"]
    
    # Lógica de razonamiento simulada
    if not observations:
        thought = f"Necesito buscar información sobre: {goal}"
        next_action = {"tool": "search", "input": goal}
    elif iteration < 2:
        last_obs = observations[-1]
        thought = f"He obtenido: '{last_obs[:50]}...'. Debo analizar más."
        next_action = {"tool": "search", "input": f"detalles {goal}"}
    else:
        thought = "Tengo suficiente información para responder."
        next_action = {"tool": "final_answer", "input": ""}
    
    return {
        "thoughts": [f"💭 Iteración {iteration + 1}: {thought}"],
        "actions": [next_action],
        "iteration": iteration + 1
    }


def act(state: ReActState) -> dict:
    """Ejecuta la acción decidida."""
    last_action = state["actions"][-1]
    tool_name = last_action["tool"]
    tool_input = last_action["input"]
    
    if tool_name == "final_answer":
        return {"status": "completed"}
    
    # Ejecutar herramienta
    tool_fn = TOOLS.get(tool_name)
    if tool_fn:
        result = tool_fn(tool_input)
    else:
        result = f"Herramienta {tool_name} no encontrada"
    
    return {
        "observations": [f"🔍 [{tool_name}]: {result}"]
    }


def synthesize(state: ReActState) -> dict:
    """Sintetiza la respuesta final."""
    observations = state["observations"]
    goal = state["goal"]
    
    # Combinar observaciones
    combined = " | ".join(observations)
    answer = f"Sobre '{goal}': {combined}"
    
    return {
        "final_answer": answer,
        "thoughts": ["✅ Respuesta sintetizada"]
    }


# === ROUTING ===

def should_continue(state: ReActState) -> Literal["continue", "finish", "max_reached"]:
    """Decide si continuar el loop ReAct."""
    if state.get("status") == "completed":
        return "finish"
    if state["iteration"] >= state["max_iterations"]:
        return "max_reached"
    return "continue"


# === CONSTRUIR GRAFO ReACT ===

def build_react_agent():
    graph = StateGraph(ReActState)
    
    graph.add_node("think", think)
    graph.add_node("act", act)
    graph.add_node("synthesize", synthesize)
    
    # Flujo inicial
    graph.add_edge(START, "think")
    graph.add_edge("think", "act")
    
    # ⭐ LOOP CONDICIONAL
    graph.add_conditional_edges(
        source="act",
        path=should_continue,
        path_map={
            "continue": "think",      # 🔄 Loop
            "finish": "synthesize",    # ✅ Terminar
            "max_reached": "synthesize"  # ⏱️ Timeout
        }
    )
    
    graph.add_edge("synthesize", END)
    
    return graph.compile()


# === EJECUTAR ===

if __name__ == "__main__":
    app = build_react_agent()
    
    initial_state = {
        "goal": "¿Qué es LangGraph y cómo funciona?",
        "thoughts": [],
        "actions": [],
        "observations": [],
        "iteration": 0,
        "max_iterations": 3,
        "final_answer": "",
        "status": "running"
    }
    
    print("=== Agente ReAct ===\n")
    print(f"🎯 Objetivo: {initial_state['goal']}\n")
    
    result = app.invoke(initial_state)
    
    print("--- Trace de Ejecución ---")
    for thought in result["thoughts"]:
        print(f"  {thought}")
    for obs in result["observations"]:
        print(f"  {obs}")
    
    print(f"\n--- Respuesta Final ---")
    print(result["final_answer"])
```

## Salida Esperada

```
=== Agente ReAct ===

🎯 Objetivo: ¿Qué es LangGraph y cómo funciona?

--- Trace de Ejecución ---
  💭 Iteración 1: Necesito buscar información sobre: ¿Qué es LangGraph y cómo funciona?
  🔍 [search]: LangGraph es un framework para crear agentes con grafos
  💭 Iteración 2: He obtenido: 'LangGraph es un framework para crear agentes...'. Debo analizar más.
  🔍 [search]: LangGraph es un framework para crear agentes con grafos
  💭 Iteración 3: Tengo suficiente información para responder.
  ✅ Respuesta sintetizada

--- Respuesta Final ---
Sobre '¿Qué es LangGraph y cómo funciona?': 🔍 [search]: LangGraph es un framework para crear agentes con grafos | 🔍 [search]: LangGraph es un framework para crear agentes con grafos
```

## Diagrama ReAct

```
         ┌─────────────────────────────────────┐
         │         REASON (Think)              │
         │  "¿Qué debo hacer para lograr X?"   │
         └─────────────┬───────────────────────┘
                       ▼
         ┌─────────────────────────────────────┐
         │           ACT (Execute)             │
         │  Ejecutar tool seleccionada         │
         └─────────────┬───────────────────────┘
                       ▼
         ┌─────────────────────────────────────┐
         │         OBSERVE (Result)            │
         │  Guardar resultado en observations  │
         └─────────────┬───────────────────────┘
                       ▼
              ┌────────────────┐
              │  ¿Terminado?   │
              └───────┬────────┘
                 NO   │   YES
                  ↑   │    ↓
                  │   │  ┌──────────────┐
                  └───┘  │  SYNTHESIZE  │
                         └──────────────┘
```

---

**🎉 ¡Nivel 2 Completado!**

Has aprendido los patrones core de LangGraph. En el Nivel 3, verás multi-agentes, subgrafos y streaming.

[← Anterior](04_tool_calling.md) | [Siguiente Nivel: Level 3 →](../Level%203%20-%20Advanced%20Patterns/README.md)
