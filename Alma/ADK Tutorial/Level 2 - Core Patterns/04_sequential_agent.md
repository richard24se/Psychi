# 04 - SequentialAgent

## ¿Qué es SequentialAgent?

**SequentialAgent** ejecuta sus sub-agents uno tras otro en orden:

```
Input → [Agent A] → [Agent B] → [Agent C] → Output
```

Es ideal para pipelines donde cada paso depende del anterior.

## Sintaxis Básica

```python
from google.adk.agents import Agent, SequentialAgent

# Definir sub-agents
step1 = Agent(name="step1", model="gemini-2.0-flash", ...)
step2 = Agent(name="step2", model="gemini-2.0-flash", ...)
step3 = Agent(name="step3", model="gemini-2.0-flash", ...)

# Crear pipeline secuencial
pipeline = SequentialAgent(
    name="my_pipeline",
    sub_agents=[step1, step2, step3]
)
```

## Pasar Datos entre Steps

Usa `output_key` para guardar y leer del state:

```python
# Step 1: Extrae información
extractor = Agent(
    name="extractor",
    model="gemini-2.0-flash",
    instruction="Extrae el tema principal del texto del usuario.",
    output_key="tema"  # Guarda en state["tema"]
)

# Step 2: Investiga (lee del state)
researcher = Agent(
    name="researcher",
    model="gemini-2.0-flash",
    instruction="""
    Investiga sobre el tema: {tema}
    Proporciona 3 puntos clave.
    """,
    output_key="investigacion"
)

# Step 3: Formatea respuesta (lee investigación)
formatter = Agent(
    name="formatter",
    model="gemini-2.0-flash",
    instruction="""
    Formatea esta investigación de manera amigable:
    {investigacion}
    """
)

# Pipeline completo
root_agent = SequentialAgent(
    name="research_pipeline",
    sub_agents=[extractor, researcher, formatter]
)
```

## Ejemplo Completo: Content Pipeline

```python
# content_pipeline/agent.py
"""
Pipeline para generar contenido estructurado.
"""
import logging
from google.adk.agents import Agent, SequentialAgent

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


# Step 1: Analizar input
analyzer = Agent(
    name="content_analyzer",
    model="gemini-2.0-flash",
    instruction="""
    Analiza el tema proporcionado por el usuario.
    
    Identifica:
    1. Tema principal
    2. Audiencia objetivo
    3. Tono recomendado
    
    Responde en formato estructurado.
    """,
    output_key="analysis"
)


# Step 2: Generar outline
outliner = Agent(
    name="outline_generator",
    model="gemini-2.0-flash",
    instruction="""
    Basándote en este análisis:
    {analysis}
    
    Genera un outline con:
    - Título atractivo
    - 3-5 secciones principales
    - Puntos clave por sección
    """,
    output_key="outline"
)


# Step 3: Escribir contenido
writer = Agent(
    name="content_writer",
    model="gemini-2.0-flash",
    instruction="""
    Usando este outline:
    {outline}
    
    Escribe el contenido completo.
    - Usa markdown
    - Incluye ejemplos
    - Máximo 500 palabras
    """
)


# Pipeline principal
root_agent = SequentialAgent(
    name="content_creation_pipeline",
    description="Pipeline para crear contenido de calidad",
    sub_agents=[analyzer, outliner, writer]
)

logger.info("Content Pipeline inicializado")
```

## Diagrama de Flujo

```
┌─────────────────────────────────────────────────────────────────┐
│                   SequentialAgent                                │
│                 "content_creation_pipeline"                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Usuario: "Escribe sobre machine learning"                       │
│                           │                                      │
│                           ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  1. content_analyzer                                     │    │
│  │     Input: mensaje usuario                               │    │
│  │     Output: state["analysis"] = {tema, audiencia, tono}  │    │
│  └─────────────────────────────────────────────────────────┘    │
│                           │                                      │
│                           ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  2. outline_generator                                    │    │
│  │     Input: {analysis} del state                          │    │
│  │     Output: state["outline"] = estructura del artículo   │    │
│  └─────────────────────────────────────────────────────────┘    │
│                           │                                      │
│                           ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  3. content_writer                                       │    │
│  │     Input: {outline} del state                           │    │
│  │     Output: contenido final                              │    │
│  └─────────────────────────────────────────────────────────┘    │
│                           │                                      │
│                           ▼                                      │
│  Respuesta: Artículo sobre ML formateado                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Casos de Uso

| Caso | Pipeline |
|------|----------|
| **ETL** | Extract → Transform → Load |
| **Contenido** | Analizar → Outline → Escribir |
| **Soporte** | Clasificar → Buscar → Responder |
| **Documentos** | Parsear → Validar → Formatear |
| **Code Review** | Analizar → Detectar Issues → Sugerir Fixes |

## Best Practices

### ✅ Usa output_key consistentemente

```python
step1 = Agent(..., output_key="data_raw")
step2 = Agent(..., instruction="Procesa {data_raw}", output_key="data_clean")
```

### ✅ Nombres descriptivos

```python
# Bien
extractor = Agent(name="text_extractor", ...)
validator = Agent(name="data_validator", ...)

# Mal
agent1 = Agent(name="agent1", ...)
```

### ✅ Logging en cada step

```python
step = Agent(
    name="processor",
    instruction="""
    Procesa los datos.
    Al inicio, indica: "Iniciando procesamiento..."
    Al final, indica: "Procesamiento completado."
    """
)
```

## Próximo Paso

En el siguiente módulo, aprenderás sobre ParallelAgent y LoopAgent.

---

[← Anterior](03_workflow_agents.md) | [Siguiente: 05 - Parallel y Loop Agents →](05_parallel_loop_agents.md)
