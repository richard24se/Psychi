# 01 - Multi-Agentes

## Coordinando Múltiples Agentes

Los sistemas complejos requieren múltiples agentes especializados trabajando juntos.

## Código Completo y Ejecutable

```python
"""
Multi-Agentes en LangGraph
==========================
Supervisor que coordina agentes especializados.
"""

from typing import TypedDict, Annotated, Literal
from langgraph.graph import StateGraph, START, END
import operator


# === ESTADO COMPARTIDO ===

class MultiAgentState(TypedDict):
    """Estado compartido entre agentes."""
    task: str
    subtasks: list[dict]
    agent_outputs: Annotated[list[dict], operator.add]
    current_agent: str
    final_result: str
    log: Annotated[list[str], operator.add]


# === AGENTE SUPERVISOR ===

def supervisor(state: MultiAgentState) -> dict:
    """Analiza la tarea y asigna subtareas a agentes."""
    task = state["task"].lower()
    
    subtasks = []
    
    # Decidir qué agentes necesitamos
    if "analiza" in task or "datos" in task:
        subtasks.append({"agent": "analyst", "task": "Analizar datos"})
    
    if "escribe" in task or "redacta" in task or "documento" in task:
        subtasks.append({"agent": "writer", "task": "Redactar contenido"})
    
    if "revisa" in task or "calidad" in task:
        subtasks.append({"agent": "reviewer", "task": "Revisar calidad"})
    
    if not subtasks:
        subtasks.append({"agent": "writer", "task": task})
    
    return {
        "subtasks": subtasks,
        "log": [f"👔 Supervisor: Asignadas {len(subtasks)} subtareas"]
    }


# === AGENTES ESPECIALIZADOS ===

def analyst_agent(state: MultiAgentState) -> dict:
    """Agente especializado en análisis."""
    task = next((s for s in state["subtasks"] if s["agent"] == "analyst"), None)
    
    if not task:
        return {"log": ["📊 Analyst: No tengo tareas asignadas"]}
    
    # Simular análisis
    result = {
        "agent": "analyst",
        "output": "Análisis completado: Los datos muestran tendencia positiva",
        "metrics": {"accuracy": 0.95, "completeness": 0.88}
    }
    
    return {
        "agent_outputs": [result],
        "log": ["📊 Analyst: Análisis completado"]
    }


def writer_agent(state: MultiAgentState) -> dict:
    """Agente especializado en redacción."""
    task = next((s for s in state["subtasks"] if s["agent"] == "writer"), None)
    
    if not task:
        return {"log": ["✍️ Writer: No tengo tareas asignadas"]}
    
    # Usar outputs de otros agentes si existen
    analyst_data = next(
        (o for o in state.get("agent_outputs", []) if o["agent"] == "analyst"),
        None
    )
    
    context = f" basado en: {analyst_data['output']}" if analyst_data else ""
    
    result = {
        "agent": "writer",
        "output": f"Documento redactado{context}",
        "word_count": 250
    }
    
    return {
        "agent_outputs": [result],
        "log": ["✍️ Writer: Documento redactado"]
    }


def reviewer_agent(state: MultiAgentState) -> dict:
    """Agente especializado en revisión."""
    task = next((s for s in state["subtasks"] if s["agent"] == "reviewer"), None)
    
    if not task:
        return {"log": ["🔍 Reviewer: No tengo tareas asignadas"]}
    
    # Revisar outputs de otros agentes
    writer_output = next(
        (o for o in state.get("agent_outputs", []) if o["agent"] == "writer"),
        None
    )
    
    quality = "excelente" if writer_output else "pendiente"
    
    result = {
        "agent": "reviewer",
        "output": f"Revisión completada. Calidad: {quality}",
        "approved": True
    }
    
    return {
        "agent_outputs": [result],
        "log": ["🔍 Reviewer: Revisión completada"]
    }


# === AGREGADOR ===

def aggregator(state: MultiAgentState) -> dict:
    """Combina los outputs de todos los agentes."""
    outputs = state.get("agent_outputs", [])
    
    combined = "Resultado combinado:\n"
    for out in outputs:
        combined += f"- [{out['agent']}]: {out['output']}\n"
    
    return {
        "final_result": combined,
        "log": ["📦 Aggregator: Resultados combinados"]
    }


# === ROUTING ===

def route_to_agents(state: MultiAgentState) -> Literal["analyst", "writer", "reviewer", "aggregator"]:
    """Decide el siguiente agente basado en subtareas pendientes."""
    subtasks = state.get("subtasks", [])
    completed = [o["agent"] for o in state.get("agent_outputs", [])]
    
    for subtask in subtasks:
        agent = subtask["agent"]
        if agent not in completed:
            return agent
    
    return "aggregator"


# === CONSTRUIR GRAFO MULTI-AGENTE ===

def build_multi_agent_graph():
    graph = StateGraph(MultiAgentState)
    
    # Nodos
    graph.add_node("supervisor", supervisor)
    graph.add_node("analyst", analyst_agent)
    graph.add_node("writer", writer_agent)
    graph.add_node("reviewer", reviewer_agent)
    graph.add_node("aggregator", aggregator)
    
    # Flujo
    graph.add_edge(START, "supervisor")
    
    # Routing dinámico
    graph.add_conditional_edges(
        source="supervisor",
        path=route_to_agents,
        path_map={
            "analyst": "analyst",
            "writer": "writer",
            "reviewer": "reviewer",
            "aggregator": "aggregator"
        }
    )
    
    # Cada agente puede ir al siguiente o al agregador
    for agent in ["analyst", "writer", "reviewer"]:
        graph.add_conditional_edges(
            source=agent,
            path=route_to_agents,
            path_map={
                "analyst": "analyst",
                "writer": "writer",
                "reviewer": "reviewer",
                "aggregator": "aggregator"
            }
        )
    
    graph.add_edge("aggregator", END)
    
    return graph.compile()


# === EJECUTAR ===

if __name__ == "__main__":
    app = build_multi_agent_graph()
    
    initial_state = {
        "task": "Analiza los datos de ventas, escribe un reporte y revisa la calidad",
        "subtasks": [],
        "agent_outputs": [],
        "current_agent": "",
        "final_result": "",
        "log": []
    }
    
    print("=== Sistema Multi-Agente ===\n")
    print(f"📋 Tarea: {initial_state['task']}\n")
    
    result = app.invoke(initial_state)
    
    print("--- Log de Ejecución ---")
    for entry in result["log"]:
        print(f"  {entry}")
    
    print(f"\n--- Resultado Final ---")
    print(result["final_result"])
```

## Salida Esperada

```
=== Sistema Multi-Agente ===

📋 Tarea: Analiza los datos de ventas, escribe un reporte y revisa la calidad

--- Log de Ejecución ---
  👔 Supervisor: Asignadas 3 subtareas
  📊 Analyst: Análisis completado
  ✍️ Writer: Documento redactado
  🔍 Reviewer: Revisión completada
  📦 Aggregator: Resultados combinados

--- Resultado Final ---
Resultado combinado:
- [analyst]: Análisis completado: Los datos muestran tendencia positiva
- [writer]: Documento redactado basado en: Análisis completado: Los datos muestran tendencia positiva
- [reviewer]: Revisión completada. Calidad: excelente
```

## Patrones Multi-Agente

### 1. Supervisor (Implementado arriba)
Un agente central coordina a los demás.

### 2. Peer-to-Peer
Los agentes se comunican directamente.

### 3. Hierarchical
Capas de supervisores y trabajadores.

---

[← Level 2](../Level%202%20-%20Core%20Patterns/README.md) | [Siguiente: 02 - Subgrafos →](02_subgrafos.md)
