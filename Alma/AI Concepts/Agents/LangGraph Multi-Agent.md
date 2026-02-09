# LangGraph Multi-Agent 🔗

> Framework para orquestar agentes LLM con grafos de estado.

---

## Contenido

1. [Instalación](#instalación)
2. [Conceptos Básicos](#conceptos-básicos)
3. [Crear un Grafo](#crear-un-grafo)
4. [Multi-Agent](#multi-agent)
5. [Human in the Loop](#human-in-the-loop)

---

## Instalación

```bash
pip install langgraph langchain-openai
```

---

## Conceptos Básicos

```python
# concepts.py
"""Conceptos básicos de LangGraph."""
from typing import TypedDict, Annotated, Sequence
from langgraph.graph import StateGraph, END
from langgraph.graph.message import add_messages
import logging

logger = logging.getLogger(__name__)


# Estado del grafo
class AgentState(TypedDict):
    messages: Annotated[Sequence[dict], add_messages]
    current_agent: str
    task_complete: bool


# Nodos (funciones que procesan estado)
def agent_node(state: AgentState) -> AgentState:
    """Nodo que ejecuta un agente."""
    logger.info(f"Agent {state['current_agent']} processing")
    
    # Procesar y retornar nuevo estado
    return {
        "messages": [{"role": "assistant", "content": "Response"}]
    }


# Edges (conexiones entre nodos)
def should_continue(state: AgentState) -> str:
    """Decide siguiente nodo."""
    if state["task_complete"]:
        return END
    return "agent"
```

---

## Crear un Grafo

```python
# basic_graph.py
"""Grafo básico de LangGraph."""
from langgraph.graph import StateGraph, END
from langchain_openai import ChatOpenAI


class State(TypedDict):
    messages: list
    step: int


def chat_node(state: State) -> State:
    """Nodo de chat."""
    llm = ChatOpenAI(model="gpt-4o")
    
    response = llm.invoke(state["messages"])
    
    return {
        "messages": state["messages"] + [response],
        "step": state["step"] + 1
    }


def router(state: State) -> str:
    """Router condicional."""
    if state["step"] >= 3:
        return END
    return "chat"


# Construir grafo
builder = StateGraph(State)

# Agregar nodos
builder.add_node("chat", chat_node)

# Agregar edges
builder.set_entry_point("chat")
builder.add_conditional_edges("chat", router)

# Compilar
graph = builder.compile()


# Ejecutar
result = graph.invoke({
    "messages": [{"role": "user", "content": "Hola"}],
    "step": 0
})
```

---

## Multi-Agent

```python
# multi_agent.py
"""Sistema multi-agente con LangGraph."""
from langgraph.graph import StateGraph, END
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate


class MultiAgentState(TypedDict):
    messages: list
    current_agent: str
    final_answer: str


# Agente Investigador
def researcher(state: MultiAgentState) -> MultiAgentState:
    """Investiga y recopila información."""
    llm = ChatOpenAI(model="gpt-4o")
    prompt = ChatPromptTemplate.from_messages([
        ("system", "Eres un investigador. Recopila información relevante."),
        ("human", "{query}")
    ])
    
    chain = prompt | llm
    result = chain.invoke({"query": state["messages"][-1]["content"]})
    
    return {
        "messages": state["messages"] + [{"role": "researcher", "content": result.content}],
        "current_agent": "analyst"
    }


# Agente Analista
def analyst(state: MultiAgentState) -> MultiAgentState:
    """Analiza la información recopilada."""
    llm = ChatOpenAI(model="gpt-4o")
    
    # Obtener investigación
    research = next(m["content"] for m in state["messages"] if m["role"] == "researcher")
    
    prompt = ChatPromptTemplate.from_messages([
        ("system", "Analiza la información y extrae insights."),
        ("human", f"Investigación:\n{research}")
    ])
    
    chain = prompt | llm
    result = chain.invoke({})
    
    return {
        "messages": state["messages"] + [{"role": "analyst", "content": result.content}],
        "current_agent": "writer"
    }


# Agente Escritor
def writer(state: MultiAgentState) -> MultiAgentState:
    """Genera respuesta final."""
    llm = ChatOpenAI(model="gpt-4o")
    
    context = "\n".join([f"{m['role']}: {m['content']}" for m in state["messages"]])
    
    prompt = ChatPromptTemplate.from_messages([
        ("system", "Sintetiza todo en una respuesta clara y concisa."),
        ("human", f"Contexto:\n{context}")
    ])
    
    chain = prompt | llm
    result = chain.invoke({})
    
    return {
        "final_answer": result.content,
        "current_agent": "done"
    }


def router(state: MultiAgentState) -> str:
    """Determina siguiente agente."""
    agent_map = {
        "researcher": "researcher",
        "analyst": "analyst",
        "writer": "writer",
        "done": END
    }
    return agent_map.get(state["current_agent"], END)


# Construir grafo
builder = StateGraph(MultiAgentState)

builder.add_node("researcher", researcher)
builder.add_node("analyst", analyst)
builder.add_node("writer", writer)

builder.set_entry_point("researcher")
builder.add_edge("researcher", "analyst")
builder.add_edge("analyst", "writer")
builder.add_edge("writer", END)

graph = builder.compile()


# Ejecutar
result = graph.invoke({
    "messages": [{"role": "user", "content": "¿Cuáles son las tendencias en AI?"}],
    "current_agent": "researcher",
    "final_answer": ""
})

print(result["final_answer"])
```

---

## Human in the Loop

```python
# human_loop.py
"""Human in the loop con breakpoints."""
from langgraph.checkpoint.sqlite import SqliteSaver
from langgraph.graph import StateGraph


# Compilar con checkpoints
memory = SqliteSaver.from_conn_string(":memory:")
graph = builder.compile(checkpointer=memory, interrupt_before=["writer"])


# Ejecutar hasta el breakpoint
config = {"configurable": {"thread_id": "1"}}
result = graph.invoke(input_data, config)

# Revisar estado
print("Estado actual:", result)

# Continuar después de aprobación humana
final = graph.invoke(None, config)
```

---

## Conceptos Relacionados

- [[ReAct Pattern]] - Patrón base para agentes
- [[Multi-Agent Systems]] - Arquitecturas multi-agente
- [[Tool Use Patterns]] - Uso de herramientas
- [[Chain of Thought]] - Razonamiento paso a paso
- [[AI Concepts]] - Índice principal

---

*"LangGraph: Production-ready agent orchestration."*
