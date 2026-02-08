# 01 - API con FastAPI

## Exponiendo Grafos como APIs

Integra LangGraph con FastAPI para crear endpoints RESTful.

## Código Completo y Ejecutable

```python
"""
LangGraph + FastAPI
===================
API REST para tu agente.

Ejecutar con: uvicorn api_fastapi:app --reload
"""

from typing import TypedDict, Annotated
from fastapi import FastAPI, HTTPException
from fastapi.responses import StreamingResponse
from pydantic import BaseModel
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver
import operator
import json
import asyncio


# === ESTADO Y GRAFO ===

class AgentState(TypedDict):
    query: str
    response: str
    steps: Annotated[list[str], operator.add]


def process_query(state: AgentState) -> dict:
    query = state["query"]
    return {
        "steps": [f"Procesando: {query}"],
        "response": f"Respuesta a: {query}"
    }


def build_agent():
    graph = StateGraph(AgentState)
    graph.add_node("process", process_query)
    graph.add_edge(START, "process")
    graph.add_edge("process", END)
    
    checkpointer = MemorySaver()
    return graph.compile(checkpointer=checkpointer)


# === FASTAPI APP ===

app = FastAPI(title="LangGraph API", version="1.0")
agent = build_agent()


# === MODELOS DE REQUEST/RESPONSE ===

class QueryRequest(BaseModel):
    query: str
    thread_id: str = "default"


class QueryResponse(BaseModel):
    response: str
    steps: list[str]
    thread_id: str


# === ENDPOINTS ===

@app.post("/agent/invoke", response_model=QueryResponse)
async def invoke_agent(request: QueryRequest):
    """Ejecuta el agente y retorna la respuesta completa."""
    config = {"configurable": {"thread_id": request.thread_id}}
    
    initial_state = {
        "query": request.query,
        "response": "",
        "steps": []
    }
    
    try:
        result = agent.invoke(initial_state, config)
        return QueryResponse(
            response=result["response"],
            steps=result["steps"],
            thread_id=request.thread_id
        )
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))


@app.get("/agent/stream/{thread_id}")
async def stream_agent(thread_id: str, query: str):
    """Streaming de respuestas."""
    config = {"configurable": {"thread_id": thread_id}}
    
    initial_state = {
        "query": query,
        "response": "",
        "steps": []
    }
    
    async def generate():
        for update in agent.stream(initial_state, config):
            yield f"data: {json.dumps(update)}\n\n"
    
    return StreamingResponse(
        generate(),
        media_type="text/event-stream"
    )


@app.get("/agent/state/{thread_id}")
async def get_state(thread_id: str):
    """Obtiene el estado guardado de un thread."""
    config = {"configurable": {"thread_id": thread_id}}
    
    state = agent.get_state(config)
    if not state.values:
        raise HTTPException(status_code=404, detail="Thread not found")
    
    return state.values


@app.get("/health")
async def health_check():
    """Health check endpoint."""
    return {"status": "healthy", "service": "langgraph-api"}


# === DEMO SIN SERVIDOR ===

if __name__ == "__main__":
    print("=== Demo de API LangGraph ===\n")
    print("Para ejecutar el servidor:")
    print("  pip install fastapi uvicorn")
    print("  uvicorn api_fastapi:app --reload")
    print("\nEndpoints disponibles:")
    print("  POST /agent/invoke - Ejecutar agente")
    print("  GET  /agent/stream/{thread_id}?query=... - Streaming")
    print("  GET  /agent/state/{thread_id} - Obtener estado")
    print("  GET  /health - Health check")
    
    # Demo de invocación directa
    print("\n--- Demo Inline ---")
    
    result = agent.invoke({
        "query": "¿Cómo funciona LangGraph?",
        "response": "",
        "steps": []
    }, {"configurable": {"thread_id": "demo"}})
    
    print(f"Query: {result['query']}")
    print(f"Response: {result['response']}")
```

## Ejemplo de Uso con curl

```bash
# Invocar el agente
curl -X POST http://localhost:8000/agent/invoke \
  -H "Content-Type: application/json" \
  -d '{"query": "Hola", "thread_id": "user-123"}'

# Obtener estado
curl http://localhost:8000/agent/state/user-123

# Health check
curl http://localhost:8000/health
```

---

[← Level 3](../Level%203%20-%20Advanced%20Patterns/README.md) | [Siguiente: 02 - Testing →](02_testing.md)
