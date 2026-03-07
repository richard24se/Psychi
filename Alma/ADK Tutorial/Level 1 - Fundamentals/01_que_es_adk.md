# 01 - ¿Qué es ADK?

## El Problema

Los LLMs son potentes pero limitados:
- **Sin memoria** persistente entre llamadas
- **Sin herramientas** para interactuar con el mundo real
- **Sin coordinación** entre múltiples modelos
- **Sin estado** para conversaciones complejas

## La Solución: Agentes

Un **agente** es un LLM con:
- **Tools**: Funciones que puede ejecutar
- **Instrucciones**: Guía de comportamiento
- **Estado**: Memoria de la conversación
- **Orquestación**: Capacidad de coordinar con otros agentes

## ¿Qué es ADK?

**Agent Development Kit (ADK)** es el framework de Google para construir agentes de IA:

```
┌─────────────────────────────────────────────────┐
│                    ADK                          │
├─────────────────────────────────────────────────┤
│  ┌─────────┐  ┌─────────┐  ┌─────────────────┐  │
│  │  LLM    │  │ Tools   │  │ Workflow Agents │  │
│  │ Agents  │  │         │  │ (orchestration) │  │
│  └─────────┘  └─────────┘  └─────────────────┘  │
├─────────────────────────────────────────────────┤
│  Sessions • State • Memory • Streaming          │
├─────────────────────────────────────────────────┤
│  Gemini • GPT • Claude (via LiteLLM)            │
└─────────────────────────────────────────────────┘
```

## ¿Por qué ADK?

| Feature | ADK | LangChain | LangGraph |
|---------|-----|-----------|-----------|
| Multi-modelo | ✅ Gemini, GPT, Claude | ✅ | ✅ |
| Workflow Agents | ✅ Sequential, Parallel, Loop | ❌ | ✅ Grafos |
| Deploy nativo | ✅ Vertex AI | ❌ | ❌ |
| CLI integrado | ✅ `adk run`, `adk web` | ❌ | ❌ |
| Google ecosystem | ✅ Nativo | Integración | Integración |

## Tipos de Agentes en ADK

### 1. LLM Agents
Usan un LLM como motor para razonar y decidir.

```python
from google.adk.agents import Agent

agent = Agent(
    name="asistente",
    model="gemini-2.0-flash",
    instruction="Eres un asistente útil."
)
```

### 2. Workflow Agents
Orquestan otros agentes sin usar LLM para el flujo.

- **SequentialAgent**: Ejecuta agentes en secuencia
- **ParallelAgent**: Ejecuta agentes en paralelo
- **LoopAgent**: Ejecuta agentes en loop

### 3. Custom Agents
Extienden `BaseAgent` para lógica personalizada.

## Conceptos Clave

| Concepto | Descripción |
|----------|-------------|
| **Agent** | Unidad que ejecuta tareas usando un LLM |
| **Tool** | Función que el agente puede llamar |
| **Session** | Conversación activa con estado |
| **State** | Datos temporales de la sesión |
| **Memory** | Conocimiento persistente entre sesiones |

## Arquitectura de un Agente

```
          ┌───────────────────┐
          │     Usuario       │
          └─────────┬─────────┘
                    ▼
          ┌───────────────────┐
          │      Agent        │
          │  ┌─────────────┐  │
          │  │   LLM       │  │
          │  │ (Gemini)    │  │
          │  └──────┬──────┘  │
          │         ▼         │
          │  ┌─────────────┐  │
          │  │   Tools     │  │
          │  │ (funciones) │  │
          │  └─────────────┘  │
          └─────────┬─────────┘
                    ▼
          ┌───────────────────┐
          │  Session/State    │
          └───────────────────┘
```

## Próximo Paso

En el siguiente módulo, crearemos tu primer agente funcional.

---

[Siguiente: 02 - Tu Primer Agente →](02_tu_primer_agente.md)
