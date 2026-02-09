# ADK Tutorial - Zero to Hero 🚀

## ¿Qué es ADK?

**Agent Development Kit (ADK)** es el framework de Google para construir agentes de IA. Permite crear, orquestar y desplegar agentes con capacidades avanzadas de manera estructurada.

---

## Estructura del Tutorial

### [Level 1 - Fundamentals](Level%201%20-%20Fundamentals/) 📚
Conceptos básicos: agentes, tools, ejecución local.
1. [¿Qué es ADK?](Level%201%20-%20Fundamentals/01_que_es_adk.md)
2. [Tu Primer Agente](Level%201%20-%20Fundamentals/02_tu_primer_agente.md)
3. [LLM Agents](Level%201%20-%20Fundamentals/03_llm_agents.md)
4. [Herramientas (Tools)](Level%201%20-%20Fundamentals/04_herramientas_tools.md)
5. [Ejecutar Agente](Level%201%20-%20Fundamentals/05_ejecutar_agente.md)

---

### [Level 2 - Core Patterns](Level%202%20-%20Core%20Patterns/) 🔄
Patrones esenciales: sessions, estado, memory, Workflow Agents.
1. [Sessions y Estado](Level%202%20-%20Core%20Patterns/01_sessions_y_estado.md)
2. [Memory Storage](Level%202%20-%20Core%20Patterns/02_memory_storage.md) - RAG, embeddings, vector DBs
3. [Workflow Agents](Level%202%20-%20Core%20Patterns/03_workflow_agents.md)
4. [SequentialAgent](Level%202%20-%20Core%20Patterns/04_sequential_agent.md)
5. [Parallel y Loop Agents](Level%202%20-%20Core%20Patterns/05_parallel_loop_agents.md)

---

### [Level 3 - Advanced](Level%203%20-%20Advanced/) 🚀
Multi-agentes, sub-agents, custom agents, streaming, protocolos.
1. [Multi-Agent Systems](Level%203%20-%20Advanced/01_multi_agent_systems.md)
2. [Sub-Agents](Level%203%20-%20Advanced/02_sub_agents.md)
3. [Custom Agents](Level%203%20-%20Advanced/03_custom_agents.md) - CircuitBreaker, CacheAside
4. [Streaming](Level%203%20-%20Advanced/04_streaming.md)
5. [MCP y A2A](Level%203%20-%20Advanced/05_mcp_y_a2a.md) - Protocolos de integración

---

### [Level 4 - Production](Level%204%20-%20Production/) 🏭
Deployment, testing, monitoring, security, best practices.
1. [Vertex AI Deploy](Level%204%20-%20Production/01_vertex_ai_deploy.md)
2. [Testing (TDD/BDD)](Level%204%20-%20Production/02_testing_tdd_bdd.md)
3. [Monitoring](Level%204%20-%20Production/03_monitoring.md)
4. [Security](Level%204%20-%20Production/04_security.md) - Secure Programming
5. [Best Practices](Level%204%20-%20Production/05_best_practices.md) - Patrones, SonarQube

---

### [Level 5 - Real World Use Cases](Level%205%20-%20Use%20Cases/) 💼
Casos de uso empresariales completos con código.
1. [Sistema de Detección de Fraudes](Level%205%20-%20Use%20Cases/01_fraud_detection.md) - Banca
2. [Atención al Cliente Inteligente](Level%205%20-%20Use%20Cases/02_customer_service.md) - Soporte
3. [Sistema de Reclutamiento](Level%205%20-%20Use%20Cases/03_recruitment_system.md) - RRHH
4. [Análisis Financiero](Level%205%20-%20Use%20Cases/04_financial_analysis.md) - Trading
5. [Sistema Legal](Level%205%20-%20Use%20Cases/05_legal_assistant.md) - Contratos

---

## Quick Start

```bash
# Instalar ADK
pip install google-adk

# Crear proyecto
adk init mi_proyecto

# Ejecutar agente
adk run mi_agente
```

## Pre-requisitos

- Python 3.10+
- Cuenta Google Cloud (para Gemini API)
- `GOOGLE_API_KEY` o `GOOGLE_GENAI_API_KEY` configurado

## Arquitectura General

```
┌─────────────────────────────────────────────────────────────────┐
│                    ADK Architecture                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  User ──→ Agent ──→ Tools ──→ External APIs                    │
│              │                                                   │
│              ├──→ Sub-Agents                                    │
│              │                                                   │
│              ├──→ Memory (Sessions, State)                      │
│              │                                                   │
│              └──→ LLM (Gemini, GPT, Claude)                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Recursos Oficiales

- [Documentación ADK](https://google.github.io/adk-docs/)
- [GitHub ADK Python](https://github.com/google/adk-python)
- [Vertex AI](https://cloud.google.com/vertex-ai)

---

*"Build AI agents that think, plan, and act."*
