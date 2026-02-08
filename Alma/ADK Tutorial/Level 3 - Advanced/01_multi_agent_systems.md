# 01 - Multi-Agent Systems

## ¿Por qué Multi-Agentes?

Un solo agente puede ser limitado. Los sistemas multi-agente permiten:

- **Especialización**: Cada agente experto en una tarea
- **Escalabilidad**: Agregar agentes sin rediseñar
- **Modularidad**: Reutilizar agentes en diferentes contextos
- **Robustez**: Fallo de un agente no afecta todo el sistema

## Arquitectura Multi-Agente

```
                        ┌─────────────────────────────┐
                        │      Root Agent             │
                        │   (Orquestador/Router)      │
                        └─────────────┬───────────────┘
                                      │
            ┌─────────────────────────┼─────────────────────────┐
            │                         │                         │
            ▼                         ▼                         ▼
   ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
   │  Sales Agent    │     │  Support Agent  │     │  Billing Agent  │
   │                 │     │                 │     │                 │
   │  Tools:         │     │  Tools:         │     │  Tools:         │
   │  - get_products │     │  - search_docs  │     │  - get_invoice  │
   │  - create_quote │     │  - create_ticket│     │  - process_pay  │
   └─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Patrones de Comunicación

### 1. Delegación Jerárquica

El root agent decide qué sub-agent usar:

```python
from google.adk.agents import Agent

# Sub-agentes especializados
sales_agent = Agent(
    name="sales",
    model="gemini-2.0-flash",
    description="Experto en ventas y productos.",
    instruction="Ayudas con información de productos, precios y cotizaciones."
)

support_agent = Agent(
    name="support",
    model="gemini-2.0-flash",
    description="Experto en soporte técnico.",
    instruction="Resuelves problemas técnicos y gestionas tickets."
)

# Root agent con sub-agents
root_agent = Agent(
    name="customer_service_hub",
    model="gemini-2.0-flash",
    instruction="""
    Eres el punto de entrada de servicio al cliente.
    
    Analiza la consulta y delega al agente apropiado:
    - Ventas/productos → sales
    - Problemas técnicos → support
    """,
    sub_agents=[sales_agent, support_agent]
)
```

### 2. Pipeline Secuencial

Agentes en cadena donde cada uno agrega valor:

```python
from google.adk.agents import Agent, SequentialAgent

classifier = Agent(
    name="classifier",
    instruction="Clasifica el tipo de solicitud.",
    output_key="classification"
)

processor = Agent(
    name="processor",
    instruction="Procesa según clasificación: {classification}"
)

root_agent = SequentialAgent(
    name="pipeline",
    sub_agents=[classifier, processor]
)
```

### 3. Consenso Paralelo

Múltiples agentes opinan, luego se consolida:

```python
from google.adk.agents import Agent, ParallelAgent, SequentialAgent

# Opiniones paralelas
optimist = Agent(name="optimist", instruction="Analiza aspectos positivos.")
pessimist = Agent(name="pessimist", instruction="Identifica riesgos.")
neutral = Agent(name="analyst", instruction="Análisis objetivo.")

perspectives = ParallelAgent(
    name="perspectives",
    sub_agents=[optimist, pessimist, neutral]
)

# Consolidador
consolidator = Agent(
    name="consolidator",
    instruction="Sintetiza las perspectivas en una recomendación."
)

root_agent = SequentialAgent(
    name="decision_system",
    sub_agents=[perspectives, consolidator]
)
```

## Ejemplo Completo: Sistema de Soporte

```python
# support_system/agent.py
"""
Sistema multi-agente de soporte al cliente.
"""
import logging
from google.adk.agents import Agent

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


# Agente de FAQ
faq_agent = Agent(
    name="faq_agent",
    model="gemini-2.0-flash",
    description="Responde preguntas frecuentes sobre el producto.",
    instruction="""
    Eres el experto en preguntas frecuentes.
    
    Conocimiento:
    - Horarios: Lun-Vie 9am-6pm
    - Política de devolución: 30 días
    - Envío gratis en pedidos +$50
    
    Si no tienes la respuesta, indica que derivarás a otro agente.
    """
)


# Agente técnico
tech_agent = Agent(
    name="tech_support",
    model="gemini-2.0-flash",
    description="Resuelve problemas técnicos del producto.",
    instruction="""
    Eres el experto técnico.
    
    Proceso:
    1. Identifica el problema
    2. Proporciona pasos de solución
    3. Si no se resuelve, escalara a humano
    """
)


# Agente de ventas
sales_agent = Agent(
    name="sales_agent",
    model="gemini-2.0-flash",
    description="Ayuda con compras, precios y promociones.",
    instruction="""
    Eres el experto en ventas.
    
    - Informa sobre productos disponibles
    - Explica promociones actuales
    - Ayuda con el proceso de compra
    """
)


# Root agent (router)
root_agent = Agent(
    name="support_router",
    model="gemini-2.0-flash",
    description="Router principal de soporte al cliente.",
    instruction="""
    Eres el punto de entrada del sistema de soporte.
    
    Tu trabajo:
    1. Saludar al cliente
    2. Entender su necesidad
    3. Delegar al agente apropiado:
       - Preguntas generales → faq_agent
       - Problemas técnicos → tech_support
       - Compras/precios → sales_agent
    
    Si la consulta no es clara, pregunta para clarificar.
    """,
    sub_agents=[faq_agent, tech_agent, sales_agent]
)

logger.info("Sistema de soporte multi-agente inicializado")
```

## Patrones de Diseño para Multi-Agentes

| Patrón | Descripción | Uso |
|--------|-------------|-----|
| **Router** | Un agente decide a quién delegar | Customer service |
| **Pipeline** | Agentes en secuencia | Procesamiento de datos |
| **Supervisor** | Un agente coordina y revisa | Quality control |
| **Voting** | Múltiples agentes votan | Decisiones críticas |
| **Specialist** | Cada agente es experto | Dominios complejos |

## Próximo Paso

En el siguiente módulo, profundizaremos en sub-agents y delegación.

---

[← README](README.md) | [Siguiente: 02 - Sub-Agents →](02_sub_agents.md)
