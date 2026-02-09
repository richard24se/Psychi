# Multi-Agent Systems 🤝

> Arquitecturas donde múltiples agentes colaboran para resolver problemas complejos.

---

## Contenido

1. [Concepto](#concepto)
2. [Patrones de Colaboración](#patrones-de-colaboración)
3. [Implementación](#implementación)
4. [Frameworks](#frameworks)

---

## Concepto

Un **Multi-Agent System** (MAS) divide tareas complejas entre agentes especializados que colaboran.

```
┌─────────────────────────────────────────────────────────────────┐
│                    Multi-Agent Architecture                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                      ┌───────────────┐                          │
│                      │  Orchestrator │                          │
│                      │    Agent      │                          │
│                      └───────┬───────┘                          │
│                              │                                   │
│            ┌─────────────────┼─────────────────┐                │
│            │                 │                 │                │
│            ▼                 ▼                 ▼                │
│   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐          │
│   │  Research   │   │   Writer    │   │   Critic    │          │
│   │    Agent    │   │   Agent     │   │   Agent     │          │
│   │             │   │             │   │             │          │
│   │ Tools:      │   │ Tools:      │   │ Tools:      │          │
│   │ - Search    │   │ - Markdown  │   │ - Analyze   │          │
│   │ - Summarize │   │ - Format    │   │ - Score     │          │
│   └─────────────┘   └─────────────┘   └─────────────┘          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Patrones de Colaboración

### 1. Jerárquico (Supervisor)

```python
# patterns/hierarchical.py
"""Patrón jerárquico con supervisor."""
import logging
from typing import Dict, List
from dataclasses import dataclass

logger = logging.getLogger(__name__)


@dataclass
class Message:
    """Mensaje entre agentes."""
    from_agent: str
    to_agent: str
    content: str
    message_type: str = "task"  # task, result, feedback


class SupervisorPattern:
    """
    Patrón donde un supervisor coordina agentes especializados.
    
    El supervisor:
    - Recibe la tarea
    - Decide qué agente(s) usar
    - Combina resultados
    """
    
    def __init__(self, supervisor_llm, agents: Dict[str, "Agent"]):
        self.supervisor = supervisor_llm
        self.agents = agents
    
    def route_task(self, task: str) -> str:
        """
        Decide qué agente debe manejar la tarea.
        
        Args:
            task: Descripción de la tarea.
        
        Returns:
            str: Nombre del agente seleccionado.
        """
        prompt = f"""
        Eres un supervisor que asigna tareas a agentes especializados.
        
        Agentes disponibles:
        {self._format_agents()}
        
        Tarea: {task}
        
        ¿Cuál agente debe manejar esta tarea? Responde SOLO con el nombre.
        """
        
        response = self.supervisor.complete(prompt)
        agent_name = response.strip()
        
        logger.info(f"Routed task to: {agent_name}")
        return agent_name
    
    def run(self, task: str) -> str:
        """Ejecuta tarea con el agente apropiado."""
        agent_name = self.route_task(task)
        
        if agent_name not in self.agents:
            return f"Error: Agent '{agent_name}' not found"
        
        return self.agents[agent_name].run(task)
    
    def _format_agents(self) -> str:
        """Formatea descripción de agentes."""
        lines = []
        for name, agent in self.agents.items():
            lines.append(f"- {name}: {agent.description}")
        return "\n".join(lines)
```

### 2. Secuencial (Pipeline)

```python
# patterns/sequential.py
"""Patrón secuencial/pipeline."""
import logging
from typing import List

logger = logging.getLogger(__name__)


class SequentialPattern:
    """
    Agentes trabajan en secuencia, cada uno procesando
    el output del anterior.
    
    Ejemplo: Researcher → Writer → Editor → Reviewer
    """
    
    def __init__(self, agents: List["Agent"]):
        self.agents = agents
    
    def run(self, initial_input: str) -> str:
        """
        Ejecuta pipeline secuencial.
        
        Args:
            initial_input: Input inicial.
        
        Returns:
            str: Output final después de todos los agentes.
        """
        current_output = initial_input
        
        for i, agent in enumerate(self.agents):
            logger.info(f"Step {i+1}: {agent.name}")
            
            current_output = agent.run(current_output)
            
            logger.debug(f"Output: {current_output[:100]}...")
        
        return current_output


# Uso
pipeline = SequentialPattern([
    ResearcherAgent(),   # Investiga el tema
    WriterAgent(),       # Escribe el contenido
    EditorAgent(),       # Mejora estilo
    ReviewerAgent()      # Verifica calidad
])

result = pipeline.run("Escribir un artículo sobre IA generativa")
```

### 3. Debate/Crítica

```python
# patterns/debate.py
"""Patrón de debate entre agentes."""
import logging

logger = logging.getLogger(__name__)


class DebatePattern:
    """
    Dos o más agentes debaten hasta llegar a consenso.
    
    Útil para:
    - Mejorar calidad de respuestas
    - Encontrar errores
    - Explorar múltiples perspectivas
    """
    
    def __init__(
        self,
        proposer,      # Agente que propone
        critic,        # Agente que critica
        judge,         # Agente que decide
        max_rounds: int = 3
    ):
        self.proposer = proposer
        self.critic = critic
        self.judge = judge
        self.max_rounds = max_rounds
    
    def run(self, task: str) -> dict:
        """
        Ejecuta debate.
        
        Args:
            task: Tarea a resolver.
        
        Returns:
            dict: Resultado con propuesta final y historial.
        """
        history = []
        
        # Propuesta inicial
        proposal = self.proposer.run(task)
        history.append({"agent": "proposer", "content": proposal})
        logger.info(f"Initial proposal: {proposal[:100]}...")
        
        for round_num in range(self.max_rounds):
            # Crítica
            critique = self.critic.run(f"""
            Tarea original: {task}
            Propuesta actual: {proposal}
            
            Critica la propuesta. Identifica problemas y sugiere mejoras.
            """)
            history.append({"agent": "critic", "content": critique})
            logger.info(f"Round {round_num + 1} critique received")
            
            # Verificar si el crítico está satisfecho
            if "apruebo" in critique.lower() or "excelente" in critique.lower():
                break
            
            # Revisión basada en crítica
            proposal = self.proposer.run(f"""
            Tarea original: {task}
            Tu propuesta anterior: {proposal}
            Crítica recibida: {critique}
            
            Mejora tu propuesta basándote en la crítica.
            """)
            history.append({"agent": "proposer", "content": proposal})
        
        # Juicio final
        final_decision = self.judge.run(f"""
        Tarea: {task}
        
        Historial del debate:
        {self._format_history(history)}
        
        Da tu veredicto final y la mejor respuesta.
        """)
        
        return {
            "final_answer": final_decision,
            "debate_history": history,
            "rounds": round_num + 1
        }
    
    def _format_history(self, history: list) -> str:
        """Formatea historial del debate."""
        lines = []
        for entry in history:
            lines.append(f"[{entry['agent']}]: {entry['content'][:200]}...")
        return "\n\n".join(lines)
```

### 4. Colaborativo (Peer-to-Peer)

```python
# patterns/collaborative.py
"""Patrón colaborativo peer-to-peer."""
import logging
from typing import Dict, List

logger = logging.getLogger(__name__)


class CollaborativePattern:
    """
    Agentes colaboran como pares, pasándose información.
    
    Similar a un equipo humano donde cada miembro contribuye.
    """
    
    def __init__(self, agents: Dict[str, "Agent"]):
        self.agents = agents
        self.shared_memory = {}  # Memoria compartida
    
    def broadcast(self, message: str, from_agent: str):
        """Envía mensaje a todos los agentes."""
        logger.info(f"Broadcast from {from_agent}: {message[:50]}...")
        
        for name, agent in self.agents.items():
            if name != from_agent:
                agent.receive_message(from_agent, message)
    
    def run_collaborative_task(
        self,
        task: str,
        max_iterations: int = 5
    ) -> str:
        """
        Ejecuta tarea colaborativa.
        
        Args:
            task: Tarea a resolver.
            max_iterations: Máximo de iteraciones.
        
        Returns:
            str: Resultado combinado.
        """
        # Inicializar memoria con la tarea
        self.shared_memory["task"] = task
        self.shared_memory["contributions"] = {}
        
        for iteration in range(max_iterations):
            logger.info(f"Iteration {iteration + 1}")
            
            # Cada agente contribuye
            for name, agent in self.agents.items():
                contribution = agent.contribute(
                    task=task,
                    shared_memory=self.shared_memory
                )
                self.shared_memory["contributions"][name] = contribution
            
            # Verificar si hay consenso
            if self._has_consensus():
                break
        
        # Combinar contribuciones
        return self._synthesize_result()
    
    def _has_consensus(self) -> bool:
        """Verifica si los agentes llegaron a consenso."""
        # Lógica simplificada
        return len(self.shared_memory["contributions"]) == len(self.agents)
    
    def _synthesize_result(self) -> str:
        """Combina todas las contribuciones."""
        contributions = self.shared_memory["contributions"]
        return "\n\n".join([
            f"## {name}\n{content}"
            for name, content in contributions.items()
        ])
```

---

## Frameworks

### Comparación

| Framework | Foco | Complejidad | Uso |
|-----------|------|-------------|-----|
| **[[CrewAI Patterns]]** | Equipos con roles | Baja | General |
| **[[LangGraph]]** | Grafos de estado | Media | Flujos complejos |
| **AutoGen** | Conversaciones | Media | Investigación |
| **[[Google ADK]]** | Enterprise | Alta | Producción |

---

## Conceptos Relacionados

- [[ReAct Pattern]] - Patrón para agentes individuales
- [[Agent Memory Systems]] - Memoria de agentes
- [[Tool Use Patterns]] - Herramientas para agentes
- [[A2A - Agent to Agent Protocol]] - Protocolo de comunicación
- [[LangGraph]] - Framework de grafos de agentes
- [[CrewAI Patterns]] - Framework de equipos
- [[AI Concepts]] - Índice principal

---

*"The whole is greater than the sum of its parts." - Aristotle*
