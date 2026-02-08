# 03 - Workflow Agents

## ¿Qué son los Workflow Agents?

Los **Workflow Agents** orquestan otros agentes sin usar un LLM para el control de flujo. Son determinísticos y predecibles.

```
                    ┌───────────────────┐
                    │  Workflow Agent   │
                    │  (orquestador)    │
                    └─────────┬─────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
    ┌───────────┐       ┌───────────┐       ┌───────────┐
    │  Agent 1  │       │  Agent 2  │       │  Agent 3  │
    │  (LLM)    │       │  (LLM)    │       │  (LLM)    │
    └───────────┘       └───────────┘       └───────────┘
```

## Tipos de Workflow Agents

| Tipo | Patrón | Uso |
|------|--------|-----|
| **SequentialAgent** | A → B → C | Pipelines paso a paso |
| **ParallelAgent** | A ∥ B ∥ C | Tareas independientes simultáneas |
| **LoopAgent** | A → A → ... | Iteración hasta condición |

## LLM Agent vs Workflow Agent

| Aspecto | LLM Agent | Workflow Agent |
|---------|-----------|----------------|
| Control de flujo | LLM decide | Determinístico |
| Predecibilidad | Variable | 100% predecible |
| Costo | Tokens por decisión | Sin costo extra |
| Flexibilidad | Alta | Estructurada |
| Uso | Tareas complejas | Pipelines definidos |

## Cuándo Usar Cada Tipo

### Usa LLM Agent cuando:
- El flujo depende del contenido del mensaje
- Necesitas razonamiento dinámico
- Las decisiones son complejas

### Usa Workflow Agent cuando:
- El flujo es predefinido (ETL, pipelines)
- Necesitas garantías de ejecución
- Quieres reducir costos de tokens

## Arquitectura de Composición

Los Workflow Agents usan `sub_agents`:

```python
from google.adk.agents import Agent, SequentialAgent

# Agentes individuales
step1 = Agent(name="extractor", ...)
step2 = Agent(name="processor", ...)
step3 = Agent(name="formatter", ...)

# Workflow que los orquesta
pipeline = SequentialAgent(
    name="data_pipeline",
    sub_agents=[step1, step2, step3]
)
```

## Compartir Estado entre Sub-Agents

Los sub-agents comparten el mismo `InvocationContext`, permitiendo pasar datos via state:

```python
# Agent 1: guarda en state
step1 = Agent(
    name="extractor",
    instruction="Extrae el nombre del mensaje",
    output_key="nombre"  # Guarda en state["nombre"]
)

# Agent 2: lee del state
step2 = Agent(
    name="greeter",
    instruction="Saluda al usuario por su nombre: {nombre}"
)
```

## Ejemplo Visual: Pipeline de Procesamiento

```
┌─────────────────────────────────────────────────────────────┐
│                    SequentialAgent                           │
│                    "content_pipeline"                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐   │
│  │  Extractor   │ →  │  Analyzer    │ →  │  Formatter   │   │
│  │              │    │              │    │              │   │
│  │ output_key:  │    │ Lee:         │    │ Lee:         │   │
│  │ "raw_data"   │    │ {raw_data}   │    │ {analysis}   │   │
│  │              │    │              │    │              │   │
│  │              │    │ output_key:  │    │ Responde     │   │
│  │              │    │ "analysis"   │    │ al usuario   │   │
│  └──────────────┘    └──────────────┘    └──────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Patrones Comunes

### 1. Pipeline ETL

```python
extract = Agent(name="extract", output_key="raw")
transform = Agent(name="transform", output_key="clean")
load = Agent(name="load", ...)

etl_pipeline = SequentialAgent(
    name="etl",
    sub_agents=[extract, transform, load]
)
```

### 2. Análisis Multi-Perspectiva

```python
legal = Agent(name="legal_review", output_key="legal")
technical = Agent(name="tech_review", output_key="tech")
business = Agent(name="biz_review", output_key="business")

# Ejecutar en paralelo
multi_review = ParallelAgent(
    name="reviews",
    sub_agents=[legal, technical, business]
)
```

### 3. Refinamiento Iterativo

```python
refiner = Agent(
    name="refiner",
    instruction="Mejora el texto. Si es perfecto, responde 'DONE'."
)

refinement_loop = LoopAgent(
    name="refine_loop",
    sub_agents=[refiner],
    max_iterations=5
)
```

## Próximo Paso

En los siguientes módulos, exploraremos cada Workflow Agent en detalle.

---

[← Anterior](02_memory_storage.md) | [Siguiente: 04 - SequentialAgent →](04_sequential_agent.md)
