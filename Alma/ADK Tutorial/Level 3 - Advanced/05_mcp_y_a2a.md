# 05 - MCP y A2A

## Model Context Protocol (MCP)

**MCP** es un protocolo abierto para conectar asistentes de IA con fuentes de datos y herramientas externas.

### ¿Qué problema resuelve?

```
Antes de MCP:
┌─────────┐     ┌─────────────────────────────────┐
│  Agent  │────→│ Integración custom por servicio │
└─────────┘     └─────────────────────────────────┘
                       ↓        ↓        ↓
                    Google   Slack   GitHub  (cada uno diferente)

Con MCP:
┌─────────┐     ┌─────────┐
│  Agent  │────→│   MCP   │────→ Cualquier servicio MCP
└─────────┘     └─────────┘
```

### Componentes de MCP

| Componente | Descripción |
|------------|-------------|
| **Client** | El agente que consume servicios |
| **Server** | Proveedor de recursos/tools |
| **Resources** | Datos estáticos (documentos, configs) |
| **Tools** | Acciones ejecutables |
| **Prompts** | Templates reutilizables |

### Usar MCP en ADK

```python
from google.adk.agents import Agent
from google.adk.tools.mcp import MCPToolset

# Conectar a servidor MCP
mcp_tools = MCPToolset.from_server(
    server_url="http://localhost:3000/mcp",
    # o server_command="npx @modelcontextprotocol/server-memory"
)

# Usar en agente
root_agent = Agent(
    name="mcp_agent",
    model="gemini-2.0-flash",
    instruction="Usa las herramientas disponibles para ayudar al usuario.",
    tools=[mcp_tools]
)
```

### Ejemplo: MCP con Memory Server

```python
# mcp_memory_agent.py
"""
Agente con MCP Memory Server para persistencia.
"""
import logging
from google.adk.agents import Agent
from google.adk.tools.mcp import MCPToolset

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Conectar a MCP Memory Server
# Primero ejecutar: npx @modelcontextprotocol/server-memory
memory_tools = MCPToolset.from_server(
    server_command="npx",
    server_args=["@modelcontextprotocol/server-memory"],
    tools=["store_memory", "retrieve_memory", "search_memories"]
)

root_agent = Agent(
    name="memory_agent",
    model="gemini-2.0-flash",
    description="Agente con memoria persistente via MCP.",
    instruction="""
    Eres un asistente con memoria a largo plazo.
    
    - Usa store_memory para guardar información importante
    - Usa retrieve_memory para recordar datos específicos
    - Usa search_memories para buscar en tu memoria
    
    Siempre recuerda información relevante sobre el usuario.
    """,
    tools=[memory_tools]
)

logger.info("MCP Memory Agent inicializado")
```

---

## Agent-to-Agent Protocol (A2A)

**A2A** es el protocolo de Google para comunicación entre agentes de diferentes sistemas.

### Arquitectura A2A

```
┌─────────────────────────────────────────────────────────────┐
│                    Sistema A                                 │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                 Agent A                               │   │
│  │            (ADK / Vertex AI)                         │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────────┘
                          │ A2A Protocol (HTTP/gRPC)
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    Sistema B                                 │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                 Agent B                               │   │
│  │         (LangGraph / CrewAI / Otro)                  │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Casos de Uso

| Caso | Descripción |
|------|-------------|
| **Multi-Cloud** | Agentes en GCP hablando con agentes en AWS |
| **Multi-Framework** | ADK + LangGraph + CrewAI colaborando |
| **Microservicios** | Cada servicio tiene su agente especializado |
| **Federación** | Empresas compartiendo capacidades de agentes |

### Conceptos A2A

```python
# Definición conceptual de A2A
a2a_message = {
    "task": {
        "description": "Analiza este documento",
        "context": {"document_url": "..."},
        "constraints": ["respuesta en español", "max 500 palabras"]
    },
    "sender": {
        "agent_id": "coordinator@company-a.com",
        "capabilities": ["orchestration", "summarization"]
    },
    "recipient": {
        "agent_id": "analyst@company-b.com",
        "required_capabilities": ["document_analysis"]
    }
}
```

### A2A en ADK (Conceptual)

```python
# a2a_agent.py
"""
Agente que se comunica via A2A con otros sistemas.
"""
import logging
from google.adk.agents import Agent
from google.adk.protocols.a2a import A2AClient

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


# Cliente A2A para conectar con agentes externos
a2a_client = A2AClient(
    registry_url="https://agents.example.com/registry",
    auth_token="..."
)


async def delegate_to_external_agent(
    task: str,
    required_capability: str
) -> dict:
    """
    Delega tarea a un agente externo via A2A.
    
    Args:
        task: Descripción de la tarea.
        required_capability: Capacidad requerida del agente.
    
    Returns:
        dict: Resultado del agente externo.
    """
    # Buscar agente con la capacidad requerida
    agents = await a2a_client.discover_agents(
        capability=required_capability
    )
    
    if not agents:
        return {"error": f"No agent found with capability: {required_capability}"}
    
    # Enviar tarea al agente
    result = await a2a_client.send_task(
        agent_id=agents[0].id,
        task=task
    )
    
    logger.info(f"Tarea completada por agente externo: {agents[0].id}")
    return result


# Agente local que puede delegar
root_agent = Agent(
    name="a2a_coordinator",
    model="gemini-2.0-flash",
    instruction="""
    Eres un coordinador que puede delegar tareas a agentes externos.
    
    Cuando una tarea requiere capacidades especializadas que no tienes:
    1. Identifica la capacidad necesaria
    2. Usa delegate_to_external_agent para delegarla
    3. Integra el resultado en tu respuesta
    """,
    tools=[delegate_to_external_agent]
)
```

---

## MCP vs A2A

| Aspecto | MCP | A2A |
|---------|-----|-----|
| **Propósito** | Conectar con datos/herramientas | Comunicación entre agentes |
| **Modelo** | Cliente-Servidor | Peer-to-peer |
| **Alcance** | Un agente + recursos | Múltiples agentes colaborando |
| **Estándar** | Anthropic | Google |
| **Uso típico** | Integrar APIs, DBs | Sistemas multi-agente distribuidos |

## Resumen del Nivel 3

Has aprendido:
1. ✅ Multi-agent systems y arquitecturas
2. ✅ Sub-agents y delegación
3. ✅ Custom Agents con patrones de diseño
4. ✅ Streaming de respuestas
5. ✅ MCP para integraciones externas
6. ✅ A2A para comunicación entre agentes

## Próximo Nivel

En el **Level 4: Production**, aprenderás:
- Deployment en Vertex AI
- Testing (TDD/BDD)
- Monitoring y observabilidad
- Best practices y seguridad

---

[← Anterior](04_streaming.md) | [Siguiente Nivel: Production →](../Level%204%20-%20Production/)
