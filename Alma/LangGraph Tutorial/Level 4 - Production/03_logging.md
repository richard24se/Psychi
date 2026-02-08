# 03 - Logging y Observability

## Monitoreando Agentes en Producción

Logging efectivo es crucial para debuggear y optimizar.

## Código Completo y Ejecutable

```python
"""
Logging en LangGraph
====================
Observabilidad para agentes.
"""

from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, START, END
import operator
import logging
import time
import json
from datetime import datetime
from functools import wraps


# === CONFIGURAR LOGGING ===

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s | %(levelname)s | %(name)s | %(message)s',
    datefmt='%Y-%m-%d %H:%M:%S'
)

logger = logging.getLogger("langgraph.agent")


# === DECORATOR PARA LOGGING DE NODOS ===

def log_node(func):
    """Decorator que agrega logging automático a nodos."""
    @wraps(func)
    def wrapper(state):
        node_name = func.__name__
        start_time = time.time()
        
        # Log entrada
        logger.info(f"🚀 [{node_name}] Iniciando")
        logger.debug(f"[{node_name}] Estado entrada: {json.dumps(state, default=str)[:200]}")
        
        try:
            result = func(state)
            
            # Log éxito
            elapsed = time.time() - start_time
            logger.info(f"✅ [{node_name}] Completado en {elapsed:.3f}s")
            logger.debug(f"[{node_name}] Resultado: {json.dumps(result, default=str)[:200]}")
            
            return result
            
        except Exception as e:
            # Log error
            elapsed = time.time() - start_time
            logger.error(f"❌ [{node_name}] Error después de {elapsed:.3f}s: {e}")
            raise
    
    return wrapper


# === ESTADO ===

class LoggedState(TypedDict):
    user_id: str
    request: str
    response: str
    trace: Annotated[list[dict], operator.add]


# === NODOS CON LOGGING ===

@log_node
def receive_request(state: LoggedState) -> dict:
    """Recibe y valida la solicitud."""
    trace_entry = {
        "node": "receive_request",
        "timestamp": datetime.now().isoformat(),
        "action": "request_received",
        "user_id": state["user_id"]
    }
    
    return {
        "trace": [trace_entry]
    }


@log_node
def process_request(state: LoggedState) -> dict:
    """Procesa la solicitud."""
    time.sleep(0.2)  # Simular trabajo
    
    trace_entry = {
        "node": "process_request",
        "timestamp": datetime.now().isoformat(),
        "action": "processing_complete",
        "request_length": len(state["request"])
    }
    
    return {
        "response": f"Procesado: {state['request']}",
        "trace": [trace_entry]
    }


@log_node  
def finalize(state: LoggedState) -> dict:
    """Finaliza y envía respuesta."""
    trace_entry = {
        "node": "finalize",
        "timestamp": datetime.now().isoformat(),
        "action": "response_sent",
        "response_length": len(state.get("response", ""))
    }
    
    return {
        "trace": [trace_entry]
    }


# === GRAFO ===

def build_logged_graph():
    graph = StateGraph(LoggedState)
    
    graph.add_node("receive", receive_request)
    graph.add_node("process", process_request)
    graph.add_node("finalize", finalize)
    
    graph.add_edge(START, "receive")
    graph.add_edge("receive", "process")
    graph.add_edge("process", "finalize")
    graph.add_edge("finalize", END)
    
    return graph.compile()


# === EJECUTAR ===

if __name__ == "__main__":
    logger.info("=== Demo Logging LangGraph ===")
    
    app = build_logged_graph()
    
    initial_state = {
        "user_id": "user-123",
        "request": "Procesa esta solicitud de prueba",
        "response": "",
        "trace": []
    }
    
    logger.info(f"Usuario: {initial_state['user_id']}")
    logger.info(f"Request: {initial_state['request']}")
    
    result = app.invoke(initial_state)
    
    logger.info("--- Trace Completo ---")
    for entry in result["trace"]:
        logger.info(f"  {entry['node']}: {entry['action']}")
    
    logger.info(f"Response: {result['response']}")
```

## Salida Esperada

```
2024-01-15 10:30:00 | INFO | langgraph.agent | === Demo Logging LangGraph ===
2024-01-15 10:30:00 | INFO | langgraph.agent | Usuario: user-123
2024-01-15 10:30:00 | INFO | langgraph.agent | Request: Procesa esta solicitud de prueba
2024-01-15 10:30:00 | INFO | langgraph.agent | 🚀 [receive_request] Iniciando
2024-01-15 10:30:00 | INFO | langgraph.agent | ✅ [receive_request] Completado en 0.001s
2024-01-15 10:30:00 | INFO | langgraph.agent | 🚀 [process_request] Iniciando
2024-01-15 10:30:00 | INFO | langgraph.agent | ✅ [process_request] Completado en 0.203s
2024-01-15 10:30:00 | INFO | langgraph.agent | 🚀 [finalize] Iniciando
2024-01-15 10:30:00 | INFO | langgraph.agent | ✅ [finalize] Completado en 0.001s
2024-01-15 10:30:00 | INFO | langgraph.agent | --- Trace Completo ---
2024-01-15 10:30:00 | INFO | langgraph.agent |   receive_request: request_received
2024-01-15 10:30:00 | INFO | langgraph.agent |   process_request: processing_complete
2024-01-15 10:30:00 | INFO | langgraph.agent |   finalize: response_sent
```

## Integración con LangSmith

```python
import os
os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_API_KEY"] = "tu-api-key"
os.environ["LANGCHAIN_PROJECT"] = "mi-proyecto"

# LangSmith captura automáticamente todas las ejecuciones
```

---

[← Anterior](02_testing.md) | [Siguiente: 04 - Deployment →](04_deployment.md)
