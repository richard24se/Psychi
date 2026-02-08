# 04 - Streaming

## ¿Qué es Streaming?

Streaming permite ver la respuesta del agente **mientras se genera**, en lugar de esperar a que termine completamente:

```
Sin streaming:
[Espera 5 segundos...]
"Aquí está toda la respuesta completa de una vez."

Con streaming:
"Aquí" [100ms]
"está" [100ms]
"la respuesta" [100ms]
"en tiempo real..." [100ms]
```

## Beneficios

| Aspecto | Sin Streaming | Con Streaming |
|---------|---------------|---------------|
| Percepción | Lento | Instantáneo |
| UX | Espera frustrante | Interactivo |
| TTFB* | Alto | Bajo |
| Memoria | Respuesta completa | Chunks pequeños |

*TTFB = Time to First Byte

## Streaming en ADK

ADK soporta streaming nativamente via el Runner:

```python
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.genai import types

async def stream_conversation():
    """Ejecuta conversación con streaming."""
    
    session_service = InMemorySessionService()
    session = await session_service.create_session(
        app_name="my_agent",
        user_id="user_1"
    )
    
    runner = Runner(
        agent=root_agent,
        app_name="my_agent",
        session_service=session_service
    )
    
    message = types.Content(
        role="user",
        parts=[types.Part(text="Explica machine learning")]
    )
    
    # Iterar sobre chunks de respuesta
    async for event in runner.run_async(
        user_id="user_1",
        session_id=session.id,
        new_message=message
    ):
        if hasattr(event, 'content') and event.content:
            for part in event.content.parts:
                if hasattr(part, 'text'):
                    print(part.text, end="", flush=True)
    
    print()  # Nueva línea al final
```

## Eventos de Streaming

Durante el streaming, recibes diferentes tipos de eventos:

| Evento | Descripción |
|--------|-------------|
| `agent_started` | Agente comenzó a procesar |
| `content_delta` | Chunk de texto |
| `tool_call` | Agente llamó una herramienta |
| `tool_result` | Resultado de herramienta |
| `agent_finished` | Agente terminó |

```python
async for event in runner.run_async(...):
    if event.type == "content_delta":
        print(event.text, end="")
    elif event.type == "tool_call":
        print(f"\n[Llamando: {event.tool_name}]")
    elif event.type == "agent_finished":
        print("\n[Fin]")
```

## Streaming en Web UI

Con `adk web`, el streaming está habilitado automáticamente:

```bash
adk web my_agent
```

La UI muestra:
- Texto apareciendo progresivamente
- Indicadores de "escribiendo..."
- Llamadas a herramientas en tiempo real

## Ejemplo: API con Streaming

```python
# api_streaming.py
"""
API FastAPI con streaming de agente.
"""
import logging
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from google.adk.agents import Agent
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.genai import types

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = FastAPI()

# Agente
agent = Agent(
    name="streaming_agent",
    model="gemini-2.0-flash",
    instruction="Responde preguntas de manera detallada."
)

# Session service (en producción, usar persistente)
session_service = InMemorySessionService()


async def generate_stream(message: str, user_id: str):
    """Generador para streaming."""
    
    # Obtener o crear sesión
    sessions = await session_service.list_sessions(
        app_name="streaming_api",
        user_id=user_id
    )
    
    if sessions:
        session = sessions[0]
    else:
        session = await session_service.create_session(
            app_name="streaming_api",
            user_id=user_id
        )
    
    runner = Runner(
        agent=agent,
        app_name="streaming_api",
        session_service=session_service
    )
    
    user_content = types.Content(
        role="user",
        parts=[types.Part(text=message)]
    )
    
    async for event in runner.run_async(
        user_id=user_id,
        session_id=session.id,
        new_message=user_content
    ):
        if hasattr(event, 'content') and event.content:
            for part in event.content.parts:
                if hasattr(part, 'text') and part.text:
                    yield part.text


@app.get("/chat/stream")
async def chat_stream(message: str, user_id: str = "default"):
    """
    Endpoint de chat con streaming.
    
    Args:
        message: Mensaje del usuario.
        user_id: ID del usuario.
    
    Returns:
        StreamingResponse: Respuesta en streaming.
    """
    return StreamingResponse(
        generate_stream(message, user_id),
        media_type="text/plain"
    )


# Correr con: uvicorn api_streaming:app --reload
```

## Consumir Streaming desde Frontend

```javascript
// frontend.js
async function chatWithStreaming(message) {
    const response = await fetch(
        `/chat/stream?message=${encodeURIComponent(message)}`
    );
    
    const reader = response.body.getReader();
    const decoder = new TextDecoder();
    
    let fullResponse = '';
    
    while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        
        const chunk = decoder.decode(value);
        fullResponse += chunk;
        
        // Actualizar UI en tiempo real
        document.getElementById('response').textContent = fullResponse;
    }
}
```

## Próximo Paso

En el siguiente módulo, aprenderás sobre MCP y el protocolo A2A.

---

[← Anterior](03_custom_agents.md) | [Siguiente: 05 - MCP y A2A →](05_mcp_y_a2a.md)
