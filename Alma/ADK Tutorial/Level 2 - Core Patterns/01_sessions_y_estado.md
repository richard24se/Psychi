# 01 - Sessions y Estado

## El Problema de la Memoria

Los LLMs son stateless. Cada llamada es independiente. Pero las conversaciones necesitan:
- Recordar mensajes anteriores
- Mantener contexto del usuario
- Acumular información durante la interacción

## Conceptos Clave

```
┌──────────────────────────────────────────────────┐
│                    Session                        │
│  ┌────────────────────────────────────────────┐  │
│  │  Events (historial de conversación)        │  │
│  │  - user: "Hola"                            │  │
│  │  - agent: "¡Hola! ¿En qué puedo ayudarte?" │  │
│  │  - user: "Busco un producto"               │  │
│  │  - tool_call: search_products(...)         │  │
│  └────────────────────────────────────────────┘  │
│                                                   │
│  ┌────────────────────────────────────────────┐  │
│  │  State (datos temporales)                  │  │
│  │  - user_name: "Juan"                       │  │
│  │  - cart_items: ["producto1", "producto2"]  │  │
│  │  - current_step: "checkout"                │  │
│  └────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

## Session

Una **Session** representa una conversación activa:

```python
from google.adk.sessions import InMemorySessionService

# Crear servicio de sesiones
session_service = InMemorySessionService()

# Crear una nueva sesión
session = await session_service.create_session(
    app_name="mi_agente",
    user_id="usuario_123"
)

print(f"Session ID: {session.id}")
```

## State (session.state)

El **State** almacena datos durante la sesión:

```python
# El state es un diccionario
session.state["nombre_usuario"] = "Juan"
session.state["items_carrito"] = []

# Acceder al state
nombre = session.state.get("nombre_usuario", "Anónimo")
```

### Usar State en Tools

```python
from google.adk.agents import Agent
from google.adk.tools import ToolContext

def agregar_al_carrito(item: str, tool_context: ToolContext) -> dict:
    """
    Agrega un item al carrito del usuario.
    
    Args:
        item: Nombre del producto a agregar.
        tool_context: Contexto con acceso al state.
    
    Returns:
        dict: Confirmación de item agregado.
    """
    # Acceder al state via tool_context
    carrito = tool_context.state.get("carrito", [])
    carrito.append(item)
    tool_context.state["carrito"] = carrito
    
    return {
        "status": "success",
        "message": f"'{item}' agregado al carrito",
        "total_items": len(carrito)
    }


def ver_carrito(tool_context: ToolContext) -> dict:
    """
    Muestra los items en el carrito.
    
    Args:
        tool_context: Contexto con acceso al state.
    
    Returns:
        dict: Lista de items en el carrito.
    """
    carrito = tool_context.state.get("carrito", [])
    return {
        "status": "success",
        "items": carrito,
        "total": len(carrito)
    }


root_agent = Agent(
    name="shopping_agent",
    model="gemini-2.0-flash",
    instruction="Asistente de compras. Ayuda al usuario a agregar productos.",
    tools=[agregar_al_carrito, ver_carrito]
)
```

## Events

Los **Events** son el historial de la conversación:

| Tipo de Event | Descripción |
|---------------|-------------|
| `user` | Mensaje del usuario |
| `agent` | Respuesta del agente |
| `tool_call` | Llamada a una herramienta |
| `tool_response` | Resultado de la herramienta |

```python
# Iterar sobre eventos de una sesión
for event in session.events:
    print(f"{event.author}: {event.content}")
```

## Output Key: Guardar Resultados en State

Usa `output_key` para guardar la respuesta del agente automáticamente:

```python
extractor_agent = Agent(
    name="extractor",
    model="gemini-2.0-flash",
    instruction="Extrae el nombre del usuario del mensaje.",
    output_key="nombre_usuario"  # Guarda respuesta en state
)

# Después de ejecutar, state["nombre_usuario"] contendrá el nombre
```

## Ejemplo Completo: Agente con Estado

```python
# stateful_agent/agent.py
"""
Agente con gestión de estado para tienda.
"""
import logging
from google.adk.agents import Agent
from google.adk.tools import ToolContext

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def set_user_name(name: str, tool_context: ToolContext) -> dict:
    """
    Guarda el nombre del usuario.
    
    Args:
        name: Nombre del usuario.
        tool_context: Contexto con acceso al state.
    """
    tool_context.state["nombre"] = name
    logger.info(f"Nombre guardado en state: {name}")
    return {"status": "success", "message": f"Guardado: {name}"}


def get_user_name(tool_context: ToolContext) -> dict:
    """
    Obtiene el nombre del usuario guardado.
    
    Args:
        tool_context: Contexto con acceso al state.
    """
    nombre = tool_context.state.get("nombre", "No registrado")
    return {"status": "success", "nombre": nombre}


def add_preference(preference: str, tool_context: ToolContext) -> dict:
    """
    Agrega una preferencia del usuario.
    
    Args:
        preference: Preferencia a guardar.
        tool_context: Contexto con acceso al state.
    """
    prefs = tool_context.state.get("preferencias", [])
    prefs.append(preference)
    tool_context.state["preferencias"] = prefs
    return {"status": "success", "total_prefs": len(prefs)}


root_agent = Agent(
    name="stateful_assistant",
    model="gemini-2.0-flash",
    description="Asistente que recuerda información del usuario.",
    instruction="""
    Eres un asistente personal que recuerda información del usuario.
    
    ## Capacidades
    - Guardar y recordar el nombre del usuario
    - Guardar preferencias del usuario
    
    ## Comportamiento
    - Al inicio, pregunta el nombre si no lo conoces
    - Usa el nombre en las respuestas
    - Recuerda las preferencias mencionadas
    """,
    tools=[set_user_name, get_user_name, add_preference]
)
```

## Próximo Paso

En el siguiente módulo, aprenderás sobre Memory para persistencia entre sesiones.

---

[← Nivel anterior](../Level%201%20-%20Fundamentals/) | [Siguiente: 02 - Memory Storage →](02_memory_storage.md)
