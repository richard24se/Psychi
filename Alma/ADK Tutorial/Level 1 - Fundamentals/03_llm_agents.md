# 03 - LLM Agents

## ¿Qué es un LLM Agent?

Un **LLM Agent** usa un Large Language Model como motor principal para:
- Entender lenguaje natural
- Razonar sobre problemas
- Decidir qué herramientas usar
- Generar respuestas

## La Clase Agent

```python
from google.adk.agents import Agent

agent = Agent(
    name="nombre_del_agente",           # Identificador único
    model="gemini-2.0-flash",           # Modelo a usar
    description="Qué hace este agente", # Para otros agentes
    instruction="Cómo debe comportarse" # System prompt
)
```

## Parámetros Principales

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `name` | str | Identificador único del agente |
| `model` | str | Modelo LLM a usar |
| `description` | str | Descripción para otros agentes (multi-agent) |
| `instruction` | str | System prompt que guía el comportamiento |
| `tools` | list | Funciones que el agente puede llamar |
| `sub_agents` | list | Agentes hijos para delegar tareas |

## Modelos Soportados

### Google Gemini (Nativo)

```python
agent = Agent(
    name="gemini_agent",
    model="gemini-2.0-flash",  # Rápido y económico
    # model="gemini-1.5-pro",  # Más capaz
    # model="gemini-1.5-flash", # Balance
    instruction="..."
)
```

### Otros Modelos (via LiteLLM)

ADK soporta otros proveedores mediante LiteLLM:

```python
# OpenAI
agent = Agent(
    name="gpt_agent",
    model="openai/gpt-4o",
    instruction="..."
)

# Anthropic Claude
agent = Agent(
    name="claude_agent",
    model="anthropic/claude-3-5-sonnet-20241022",
    instruction="..."
)
```

> [!NOTE]
> Para usar otros proveedores, configura las API keys correspondientes en `.env`:
> - `OPENAI_API_KEY` para OpenAI
> - `ANTHROPIC_API_KEY` para Anthropic

## Instrucciones Efectivas

Las instrucciones (system prompt) son cruciales. Sigue estas mejores prácticas:

### ✅ Buenas Instrucciones

```python
agent = Agent(
    name="asistente_soporte",
    model="gemini-2.0-flash",
    instruction="""
    Eres un agente de soporte técnico especializado en software.
    
    ## Tu rol
    - Ayudar a usuarios con problemas técnicos
    - Explicar conceptos de manera simple
    
    ## Reglas
    - Responde siempre en español
    - Sé conciso: máximo 3 párrafos
    - Si no sabes algo, admítelo y sugiere recursos
    
    ## Formato de respuesta
    1. Identifica el problema
    2. Proporciona la solución
    3. Ofrece recursos adicionales si aplica
    """
)
```

### ❌ Malas Instrucciones

```python
# Muy vago
agent = Agent(
    name="agente",
    model="gemini-2.0-flash",
    instruction="Ayuda al usuario"  # ❌ Sin contexto ni reglas
)
```

## Ejemplo Completo: Agente de Análisis

```python
# analista/agent.py
"""
Agente analista de datos con ADK.

Analiza texto y extrae información estructurada.
"""
import logging
from google.adk.agents import Agent

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

root_agent = Agent(
    name="analista_datos",
    model="gemini-2.0-flash",
    description="Analiza texto y extrae insights.",
    instruction="""
    Eres un analista de datos experto.
    
    ## Capacidades
    - Analizar texto y extraer entidades
    - Identificar sentimiento
    - Resumir información
    
    ## Formato de respuesta
    Siempre responde con estructura:
    
    **Resumen**: [resumen en 1-2 líneas]
    **Entidades**: [lista de entidades encontradas]
    **Sentimiento**: [positivo/negativo/neutral]
    **Insights**: [observaciones adicionales]
    
    ## Reglas
    - Responde en español
    - Sé objetivo y preciso
    - Si el texto es muy corto, indícalo
    """
)

logger.info("Agente 'analista_datos' inicializado")
```

## Configuración Avanzada

### Output Key

Guarda la respuesta del agente en el estado:

```python
agent = Agent(
    name="extractor",
    model="gemini-2.0-flash",
    instruction="Extrae el nombre del usuario del mensaje",
    output_key="nombre_usuario"  # Guarda en state['nombre_usuario']
)
```

### Generate Content Config

Configura parámetros del LLM:

```python
from google.genai.types import GenerateContentConfig

agent = Agent(
    name="creativo",
    model="gemini-2.0-flash",
    instruction="Genera ideas creativas",
    generate_content_config=GenerateContentConfig(
        temperature=0.9,  # Más creativo
        max_output_tokens=500
    )
)
```

## Próximo Paso

En el siguiente módulo, aprenderás a crear herramientas (tools) para tus agentes.

---

[← Anterior](02_tu_primer_agente.md) | [Siguiente: 04 - Herramientas (Tools) →](04_herramientas_tools.md)
