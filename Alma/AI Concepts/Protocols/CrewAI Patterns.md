# CrewAI Patterns 🚢

> Framework para orquestación de equipos de agentes AI.

---

## Concepto

```
Crew = Equipo de Agentes colaborando en una Tarea

┌─────────────────────────────────────────────┐
│                   Crew                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │Researcher│→ │ Writer   │→ │ Reviewer │  │
│  │  Agent   │  │  Agent   │  │  Agent   │  │
│  └──────────┘  └──────────┘  └──────────┘  │
└─────────────────────────────────────────────┘
```

---

## Ejemplo

```python
from crewai import Agent, Task, Crew

# Definir agentes
researcher = Agent(
    role="Senior Researcher",
    goal="Find the latest trends in AI",
    backstory="Expert in AI research with 10 years experience",
    tools=[search_tool, web_scraper]
)

writer = Agent(
    role="Technical Writer",
    goal="Write clear, engaging content",
    backstory="Expert technical writer",
)

# Definir tareas
research_task = Task(
    description="Research the latest AI trends in 2025",
    expected_output="List of 5 trends with descriptions",
    agent=researcher
)

write_task = Task(
    description="Write an article based on the research",
    expected_output="1000-word article",
    agent=writer
)

# Crear crew
crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task],
    verbose=True
)

result = crew.kickoff()
```

---

## CrewAI vs LangGraph

| Feature | CrewAI | LangGraph |
|---------|--------|-----------|
| Abstracción | Alta (roles) | Baja (grafos) |
| Flexibilidad | Limitada | Total |
| Curva | Fácil | Media |
| Multi-agent | Nativo | Manual |

---

## Conceptos Relacionados

- [[Multi-Agent Systems]] - Sistemas multi-agente
- [[LangGraph]] - LangGraph
- [[Agent Orchestration Patterns]] - Patrones
- [[AI Concepts]] - Índice

---

*"CrewAI: AI teams that work together."*
