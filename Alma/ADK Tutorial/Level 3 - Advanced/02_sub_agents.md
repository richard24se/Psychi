# 02 - Sub-Agents

## Jerarquía de Agentes

En ADK, los agentes pueden tener **sub-agents** que son como empleados especializados:

```
                    ┌─────────────────────┐
                    │    Root Agent       │
                    │    (Manager)        │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
    ┌───────────┐        ┌───────────┐        ┌───────────┐
    │ Sub-Agent │        │ Sub-Agent │        │ Sub-Agent │
    │     A     │        │     B     │        │     C     │
    └───────────┘        └───────────┘        └───────────┘
```

## Registrar Sub-Agents

```python
from google.adk.agents import Agent

# Sub-agent especializado
specialist = Agent(
    name="data_analyst",
    model="gemini-2.0-flash",
    description="Analiza datos y genera insights.",  # Crucial para routing
    instruction="Eres un analista de datos experto."
)

# Root agent con sub-agents
root_agent = Agent(
    name="manager",
    model="gemini-2.0-flash",
    instruction="Coordinas un equipo. Delega tareas apropiadamente.",
    sub_agents=[specialist]  # Lista de sub-agents
)
```

## Importancia del `description`

El **description** es clave para que el root agent sepa cuándo delegar:

```python
# ✅ Buena description
translator = Agent(
    name="translator",
    description="Traduce texto entre español, inglés y francés.",
    ...
)

# ❌ Mala description
translator = Agent(
    name="translator",
    description="Agente de traducción.",  # Muy vago
    ...
)
```

## Flujo de Delegación

```
Usuario: "¿Cuánto costó el proyecto X?"

Root Agent:
    1. Recibe mensaje
    2. Analiza: ¿Tengo la info? No
    3. Revisa sub-agents:
       - "data_analyst": Analiza datos y genera insights ✓
    4. Delega a data_analyst
    
data_analyst:
    1. Recibe contexto del root
    2. Procesa la consulta
    3. Retorna respuesta al root
    
Root Agent:
    5. Recibe respuesta
    6. Formatea y entrega al usuario
```

## Ejemplo: Equipo de Desarrollo

```python
# dev_team/agent.py
"""
Equipo de desarrollo multi-agente.
"""
import logging
from google.adk.agents import Agent

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


# Frontend specialist
frontend_dev = Agent(
    name="frontend_dev",
    model="gemini-2.0-flash",
    description="Experto en HTML, CSS, JavaScript, React y diseño UI/UX.",
    instruction="""
    Eres un desarrollador frontend senior.
    
    Especialidades:
    - React, Vue, Angular
    - CSS moderno (Tailwind, styled-components)
    - Accesibilidad (a11y)
    - Performance web
    
    Siempre proporciona código funcional y explica tu razonamiento.
    """
)


# Backend specialist
backend_dev = Agent(
    name="backend_dev",
    model="gemini-2.0-flash",
    description="Experto en Python, APIs, bases de datos y arquitectura backend.",
    instruction="""
    Eres un desarrollador backend senior.
    
    Especialidades:
    - Python (FastAPI, Django)
    - Bases de datos (PostgreSQL, MongoDB)
    - APIs REST y GraphQL
    - Patrones de diseño (MVC, DDD, Event-Driven)
    
    Proporciona código limpio siguiendo mejores prácticas.
    """
)


# DevOps specialist
devops_eng = Agent(
    name="devops_engineer",
    model="gemini-2.0-flash",
    description="Experto en Docker, Kubernetes, CI/CD y cloud (AWS/GCP).",
    instruction="""
    Eres un ingeniero DevOps senior.
    
    Especialidades:
    - Docker y Kubernetes
    - CI/CD (GitHub Actions, GitLab CI)
    - Cloud (AWS, GCP, Azure)
    - IaC (Terraform, Pulumi)
    
    Proporciona configuraciones funcionales y seguras.
    """
)


# Tech Lead (root agent)
root_agent = Agent(
    name="tech_lead",
    model="gemini-2.0-flash",
    description="Tech Lead que coordina el equipo de desarrollo.",
    instruction="""
    Eres el Tech Lead de un equipo de desarrollo.
    
    Tu equipo:
    - frontend_dev: Desarrollo frontend
    - backend_dev: Desarrollo backend  
    - devops_engineer: Infraestructura y despliegue
    
    Proceso:
    1. Analiza la solicitud del usuario
    2. Identifica qué especialista(s) necesita
    3. Delega al especialista apropiado
    4. Coordina si se necesitan múltiples especialistas
    5. Integra las respuestas en una solución coherente
    
    Si la pregunta es técnica general, puedes responder directamente.
    """,
    sub_agents=[frontend_dev, backend_dev, devops_eng]
)

logger.info("Equipo de desarrollo inicializado con 3 especialistas")
```

## Sub-Agents con Tools

Los sub-agents pueden tener sus propias tools:

```python
def query_database(query: str) -> dict:
    """Ejecuta query en la base de datos."""
    return {"status": "success", "data": [...]}

database_agent = Agent(
    name="database_agent",
    description="Consulta y gestiona bases de datos.",
    instruction="Eres un DBA experto.",
    tools=[query_database]  # Tool específica de este agent
)

root_agent = Agent(
    name="manager",
    instruction="Coordinas consultas de datos.",
    sub_agents=[database_agent]
)
```

## Anidación de Sub-Agents

Los sub-agents pueden tener sus propios sub-agents:

```python
# Nivel 2
junior_frontend = Agent(name="junior_frontend", ...)
senior_frontend = Agent(name="senior_frontend", ...)

# Nivel 1 (tiene sub-agents)
frontend_team = Agent(
    name="frontend_team",
    description="Equipo frontend completo.",
    sub_agents=[junior_frontend, senior_frontend]
)

# Root (nivel 0)
root_agent = Agent(
    name="cto",
    sub_agents=[frontend_team, backend_team, devops_team]
)
```

## Próximo Paso

En el siguiente módulo, aprenderás a crear Custom Agents con lógica personalizada.

---

[← Anterior](01_multi_agent_systems.md) | [Siguiente: 03 - Custom Agents →](03_custom_agents.md)
