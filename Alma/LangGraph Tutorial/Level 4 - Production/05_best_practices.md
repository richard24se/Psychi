# 05 - Best Practices

## Mejores Prácticas para LangGraph

Lecciones aprendidas de producción.

## 1. Estado Minimalista

```python
# ❌ MAL: Estado con datos redundantes
class BadState(TypedDict):
    raw_data: str
    parsed_data: dict
    validated_data: dict  # Redundante
    processed_data: dict  # Redundante
    final_data: dict      # Redundante

# ✅ BIEN: Solo lo necesario
class GoodState(TypedDict):
    input: str
    result: dict | None
    errors: Annotated[list[str], operator.add]
    status: str
```

## 2. Reducers Explícitos

```python
from typing import Annotated
import operator

class State(TypedDict):
    # ✅ Explícito: esto se acumula
    messages: Annotated[list[str], operator.add]
    
    # ✅ Explícito: esto se reemplaza (default)
    current_user: str
```

## 3. Nodos Pequeños y Focalizados

```python
# ❌ MAL: Nodo gigante
def do_everything(state):
    # 100 líneas de código...
    pass

# ✅ BIEN: Nodos pequeños y específicos
def validate(state): ...
def transform(state): ...
def enrich(state): ...
def format(state): ...
```

## 4. Error Handling en Cada Nodo

```python
def safe_node(state: State) -> dict:
    try:
        result = risky_operation(state)
        return {"result": result, "status": "success"}
    except ValidationError as e:
        return {"errors": [f"Validation: {e}"], "status": "validation_error"}
    except ExternalAPIError as e:
        return {"errors": [f"API: {e}"], "status": "api_error"}
    except Exception as e:
        logger.exception("Unexpected error")
        return {"errors": [f"Unexpected: {e}"], "status": "error"}
```

## 5. Timeouts y Límites

```python
import asyncio
from langgraph.graph import StateGraph

async def node_with_timeout(state):
    try:
        result = await asyncio.wait_for(
            async_operation(),
            timeout=30.0
        )
        return {"result": result}
    except asyncio.TimeoutError:
        return {"error": "Operation timed out"}

# Límite de iteraciones en loops
class State(TypedDict):
    iteration: int
    max_iterations: int  # Siempre incluir límite

def should_continue(state):
    if state["iteration"] >= state["max_iterations"]:
        return "stop"  # Prevenir loops infinitos
    return "continue"
```

## 6. Checkpointing Estratégico

```python
from langgraph.checkpoint.postgres import PostgresSaver

# Producción: usar DB persistente
checkpointer = PostgresSaver.from_conn_string(
    "postgresql://user:pass@host:5432/db"
)

# Thread IDs significativos
config = {
    "configurable": {
        "thread_id": f"user-{user_id}-session-{session_id}"
    }
}
```

## 7. Versionado de Grafos

```python
from langgraph.graph import StateGraph

def build_agent_v2():
    """Versión 2 del agente con mejoras."""
    graph = StateGraph(State)
    # ... nueva lógica
    return graph.compile()

# Mantener versiones anteriores para rollback
AGENT_VERSIONS = {
    "v1": build_agent_v1,
    "v2": build_agent_v2,
}

def get_agent(version: str = "v2"):
    return AGENT_VERSIONS[version]()
```

## 8. Testing Comprehensivo

```python
class TestAgent:
    def test_happy_path(self, agent):
        """Flujo exitoso."""
        ...
    
    def test_error_recovery(self, agent):
        """Recuperación de errores."""
        ...
    
    def test_timeout_handling(self, agent):
        """Manejo de timeouts."""
        ...
    
    def test_max_iterations(self, agent):
        """Límite de iteraciones."""
        ...
    
    def test_checkpoint_resume(self, agent):
        """Pausar y reanudar."""
        ...
```

## 9. Observabilidad

```python
import structlog

logger = structlog.get_logger()

def node_with_context(state):
    log = logger.bind(
        user_id=state.get("user_id"),
        session_id=state.get("session_id"),
        node="node_name"
    )
    
    log.info("processing_started")
    # ... lógica
    log.info("processing_complete", result_size=len(result))
    
    return result
```

## 10. Documentación Clara

```python
def my_node(state: MyState) -> dict:
    """
    Procesa la entrada y genera salida.
    
    Args:
        state: Estado actual con 'input' requerido.
        
    Returns:
        Dict con 'output' y opcionalmente 'errors'.
        
    Raises:
        No lanza excepciones - errores van al estado.
    
    Example:
        >>> my_node({"input": "test"})
        {"output": "TEST"}
    """
    ...
```

---

**🎉 ¡Felicitaciones!**

Has completado el tutorial Zero to Hero de LangGraph. Ahora tienes las herramientas para construir agentes robustos y llevarlos a producción.

## Próximos Pasos

1. Construye tu propio agente
2. Únete a la comunidad de LangChain
3. Explora LangSmith para observabilidad
4. Contribuye al proyecto

[← Anterior](04_deployment.md) | [Volver al Inicio →](../Guide%20LangGraph.md)
