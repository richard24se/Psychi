# 05 - Parallel y Loop Agents

## ParallelAgent

**ParallelAgent** ejecuta múltiples sub-agents simultáneamente:

```
                    ┌─────────┐
            ┌──────→│ Agent A │──────┐
            │       └─────────┘      │
Input ──────┼──────→┌─────────┐      ├──────→ Output
            │       │ Agent B │──────┤
            │       └─────────┘      │
            └──────→┌─────────┐──────┘
                    │ Agent C │
                    └─────────┘
```

### Sintaxis

```python
from google.adk.agents import Agent, ParallelAgent

# Agentes que se ejecutan simultáneamente
legal_review = Agent(
    name="legal",
    model="gemini-2.0-flash",
    instruction="Revisa aspectos legales del documento.",
    output_key="legal_analysis"
)

tech_review = Agent(
    name="technical",
    model="gemini-2.0-flash",
    instruction="Revisa aspectos técnicos del documento.",
    output_key="tech_analysis"
)

business_review = Agent(
    name="business",
    model="gemini-2.0-flash",
    instruction="Revisa el impacto en el negocio.",
    output_key="business_analysis"
)

# Ejecutar en paralelo
multi_review = ParallelAgent(
    name="document_review",
    sub_agents=[legal_review, tech_review, business_review]
)
```

### Caso de Uso: Análisis Multi-Perspectiva

```python
# multi_analysis/agent.py
"""
Análisis paralelo desde múltiples perspectivas.
"""
import logging
from google.adk.agents import Agent, ParallelAgent, SequentialAgent

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Análisis paralelos
sentiment = Agent(
    name="sentiment_analyzer",
    model="gemini-2.0-flash",
    instruction="Analiza el sentimiento del texto: positivo, negativo o neutral.",
    output_key="sentiment"
)

entities = Agent(
    name="entity_extractor",
    model="gemini-2.0-flash",
    instruction="Extrae entidades: personas, lugares, organizaciones.",
    output_key="entities"
)

summary = Agent(
    name="summarizer",
    model="gemini-2.0-flash",
    instruction="Resume el texto en 2-3 oraciones.",
    output_key="summary"
)

# Paralelo: ejecutar análisis simultáneos
parallel_analysis = ParallelAgent(
    name="parallel_analyzers",
    sub_agents=[sentiment, entities, summary]
)

# Consolidador: combinar resultados
consolidator = Agent(
    name="consolidator",
    model="gemini-2.0-flash",
    instruction="""
    Combina los resultados del análisis:
    - Sentimiento: {sentiment}
    - Entidades: {entities}
    - Resumen: {summary}
    
    Presenta un reporte estructurado.
    """
)

# Pipeline: paralelo → consolidar
root_agent = SequentialAgent(
    name="comprehensive_analyzer",
    sub_agents=[parallel_analysis, consolidator]
)
```

---

## LoopAgent

**LoopAgent** repite sus sub-agents hasta una condición:

```
            ┌───────────────────────────────────┐
            │              LoopAgent            │
            │                                   │
Input ──────┼──→ [Agent] ──→ ¿Condición? ──────┼──→ Output
            │        ↑            │ NO          │
            │        └────────────┘             │
            │                     │ SÍ          │
            │                     └─────────────┤
            └───────────────────────────────────┘
```

### Sintaxis

```python
from google.adk.agents import Agent, LoopAgent

refiner = Agent(
    name="refiner",
    model="gemini-2.0-flash",
    instruction="""
    Mejora el texto proporcionado.
    Si el texto es perfecto, responde exactamente: DONE
    Si necesita mejoras, proporciona la versión mejorada.
    """
)

refinement_loop = LoopAgent(
    name="iterative_refiner",
    sub_agents=[refiner],
    max_iterations=5  # Máximo 5 iteraciones
)
```

### Caso de Uso: Refinamiento Iterativo

```python
# refiner/agent.py
"""
Agente que refina texto iterativamente.
"""
import logging
from google.adk.agents import Agent, LoopAgent, SequentialAgent

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Generador inicial
generator = Agent(
    name="initial_generator",
    model="gemini-2.0-flash",
    instruction="Genera un borrador inicial sobre el tema del usuario.",
    output_key="draft"
)

# Crítico: evalúa y sugiere mejoras
critic = Agent(
    name="critic",
    model="gemini-2.0-flash",
    instruction="""
    Evalúa el texto actual: {draft}
    
    Si tiene problemas:
    - Lista los problemas específicos
    - Sugiere mejoras concretas
    
    Si es excelente, responde: APPROVED
    """,
    output_key="feedback"
)

# Refinador: aplica mejoras
refiner = Agent(
    name="refiner",
    model="gemini-2.0-flash",
    instruction="""
    Texto actual: {draft}
    Feedback: {feedback}
    
    Si el feedback es APPROVED, responde: DONE
    Si hay sugerencias, aplícalas y proporciona una versión mejorada.
    """,
    output_key="draft"  # Sobrescribe el draft
)

# Loop de crítica y refinamiento
critique_refine = SequentialAgent(
    name="critique_refine_step",
    sub_agents=[critic, refiner]
)

refinement_loop = LoopAgent(
    name="refinement_loop",
    sub_agents=[critique_refine],
    max_iterations=3
)

# Pipeline completo
root_agent = SequentialAgent(
    name="iterative_writer",
    description="Genera y refina contenido iterativamente",
    sub_agents=[generator, refinement_loop]
)
```

---

## Combinando Workflow Agents

Los Workflow Agents pueden anidarse:

```python
# Arquitectura compleja
#
# SequentialAgent (main)
#   ├── Agent (extract)
#   ├── ParallelAgent (analyze)
#   │     ├── Agent (legal)
#   │     ├── Agent (tech)
#   │     └── Agent (biz)
#   ├── LoopAgent (refine)
#   │     └── Agent (refiner)
#   └── Agent (format)

main_pipeline = SequentialAgent(
    name="main",
    sub_agents=[
        extractor,
        ParallelAgent(name="analyze", sub_agents=[legal, tech, biz]),
        LoopAgent(name="refine", sub_agents=[refiner], max_iterations=3),
        formatter
    ]
)
```

## Resumen del Nivel 2

Has aprendido:
1. ✅ Sessions y State para memoria temporal
2. ✅ Memory y RAG para conocimiento persistente
3. ✅ Workflow Agents para orquestación
4. ✅ SequentialAgent para pipelines
5. ✅ ParallelAgent y LoopAgent para flujos complejos

## Próximo Nivel

En el **Level 3: Advanced**, aprenderás:
- Multi-agent systems
- Sub-agents y delegación
- Custom Agents
- Streaming
- Protocolo Agent-to-Agent (A2A)

---

[← Anterior](04_sequential_agent.md) | [Siguiente Nivel: Advanced →](../Level%203%20-%20Advanced/)
