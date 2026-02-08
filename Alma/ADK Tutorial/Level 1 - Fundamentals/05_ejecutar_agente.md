# 05 - Ejecutar Agente

## Herramientas CLI de ADK

ADK incluye comandos para ejecutar y probar agentes localmente.

## `adk run` - Terminal Interactivo

Ejecuta el agente en modo chat por terminal:

```bash
# Desde la carpeta padre del proyecto
adk run nombre_agente
```

### Ejemplo

```bash
$ adk run weather_agent

╭─────────────────────────────────────╮
│  ADK Agent: weather_time_agent      │
│  Type 'exit' or 'quit' to stop      │
╰─────────────────────────────────────╯

User: ¿Qué clima hace en Madrid?
Agent: En Madrid hace 22°C y está soleado.

User: ¿Y qué hora es allí?
Agent: En Madrid son las 14:30:25.

User: exit
Goodbye!
```

## `adk web` - Interfaz Web

Inicia una interfaz web para interactuar con el agente:

```bash
adk web nombre_agente
```

Abre `http://localhost:8000` en tu navegador.

### Características de la UI Web

- Chat en tiempo real
- Visualización de herramientas llamadas
- Historial de conversación
- Streaming de respuestas

## Ejecutar Programáticamente

Para integrar el agente en tu aplicación:

```python
# run_agent.py
"""
Ejecutar agente programáticamente.
"""
import asyncio
import logging
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.genai import types

# Importar tu agente
from weather_agent.agent import root_agent

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


async def main():
    """Ejecuta una conversación con el agente."""
    
    # Crear servicio de sesión
    session_service = InMemorySessionService()
    
    # Crear sesión
    session = await session_service.create_session(
        app_name="weather_agent",
        user_id="usuario_1"
    )
    
    # Crear runner
    runner = Runner(
        agent=root_agent,
        app_name="weather_agent",
        session_service=session_service
    )
    
    # Enviar mensaje
    user_message = types.Content(
        role="user",
        parts=[types.Part(text="¿Qué clima hace en Barcelona?")]
    )
    
    # Procesar y obtener respuesta
    async for event in runner.run_async(
        user_id="usuario_1",
        session_id=session.id,
        new_message=user_message
    ):
        if event.is_final_response():
            response = event.content.parts[0].text
            print(f"Agent: {response}")
    
    logger.info("Conversación completada")


if __name__ == "__main__":
    asyncio.run(main())
```

## Opciones de Configuración

### Variables de Entorno

```bash
# .env
GOOGLE_API_KEY=tu-api-key

# Para otros proveedores
OPENAI_API_KEY=tu-openai-key
ANTHROPIC_API_KEY=tu-anthropic-key

# Configuración de logging
ADK_LOG_LEVEL=DEBUG
```

### Puerto de la UI Web

```bash
adk web weather_agent --port 8080
```

## Estructura de Proyecto Recomendada

```
mi_proyecto/
├── agents/
│   ├── __init__.py
│   ├── weather/
│   │   ├── __init__.py
│   │   └── agent.py
│   └── support/
│       ├── __init__.py
│       └── agent.py
├── tools/
│   ├── __init__.py
│   ├── weather_tools.py
│   └── database_tools.py
├── scripts/
│   └── run_agent.py
├── tests/
│   └── test_agents.py
├── .env
├── requirements.txt
└── README.md
```

## Debugging

### Habilitar Logs Detallados

```python
import logging

# Nivel DEBUG para ver todas las operaciones
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

# O solo para ADK
logging.getLogger('google.adk').setLevel(logging.DEBUG)
```

### Ver Llamadas a Tools

```python
def get_weather(city: str) -> dict:
    """Obtiene el clima."""
    logger.debug(f"Tool get_weather llamada con city={city}")
    # ...
    logger.debug(f"Tool get_weather retornando: {result}")
    return result
```

## Resumen del Nivel 1

Has aprendido:
1. ✅ Qué es ADK y sus componentes
2. ✅ Crear tu primer agente
3. ✅ Configurar LLM Agents con diferentes modelos
4. ✅ Crear herramientas (tools) para agentes
5. ✅ Ejecutar y probar agentes localmente

## Próximo Nivel

En el **Level 2: Core Patterns**, aprenderás:
- Sessions y gestión de estado
- Memory para persistencia
- Workflow Agents (Sequential, Parallel, Loop)

---

[← Anterior](04_herramientas_tools.md) | [Siguiente Nivel: Core Patterns →](../Level%202%20-%20Core%20Patterns/)
