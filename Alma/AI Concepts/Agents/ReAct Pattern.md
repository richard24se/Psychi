# ReAct Pattern 🔄

> Reasoning + Acting: El patrón fundamental para agentes LLM.

---

## Contenido

1. [Concepto](#concepto)
2. [El Patrón](#el-patrón)
3. [Implementación](#implementación)
4. [Comparación con otros patrones](#comparación-con-otros-patrones)

---

## Concepto

**ReAct** (Reasoning and Acting) combina **razonamiento** verbal con **acciones** en un loop interactivo.

```
┌─────────────────────────────────────────────────────────────────┐
│                        ReAct Loop                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│   │ Thought │ →  │ Action  │ →  │  Tool   │ →  │Observa- │     │
│   │  (LLM)  │    │ (LLM)   │    │ Executes│    │  tion   │     │
│   └────┬────┘    └─────────┘    └─────────┘    └────┬────┘     │
│        │                                            │           │
│        │         ¿Tengo respuesta final?            │           │
│        │                  │                         │           │
│        │            NO ───┴──── SÍ                  │           │
│        │            │           │                   │           │
│        └────────────┘           ▼                   │           │
│                          Final Answer               │           │
│                                                     │           │
│        └────────────────────────────────────────────┘           │
│                         Loop                                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## El Patrón

### Estructura de un Step ReAct

```
Thought: [Razonamiento sobre qué hacer]
Action: [Nombre de la herramienta a usar]
Action Input: [Parámetros para la herramienta]
Observation: [Resultado de ejecutar la herramienta]
```

### Ejemplo de Traza

```
User: ¿Cuál es la capital de Francia y su población actual?

Thought: Necesito buscar información sobre Francia. Primero buscaré la capital.
Action: search
Action Input: capital of France
Observation: Paris is the capital of France.

Thought: Ahora tengo la capital. Necesito buscar la población de París.
Action: search
Action Input: current population of Paris France
Observation: The population of Paris is approximately 2.1 million in the city proper...

Thought: Tengo toda la información necesaria para responder.
Final Answer: La capital de Francia es París, con una población de 
aproximadamente 2.1 millones de habitantes en la ciudad y más de 
12 millones en el área metropolitana.
```

---

## Implementación

### Prompt Template

```python
# react/prompt.py
"""Template de prompt para ReAct."""

REACT_PROMPT = """
Responde a la pregunta del usuario usando las herramientas disponibles.
Razona paso a paso antes de actuar.

Herramientas disponibles:
{tools}

Formato ESTRICTO:
Thought: [Tu razonamiento sobre qué hacer]
Action: [Nombre exacto de la herramienta]
Action Input: [Input para la herramienta como JSON]
Observation: [Resultado - NO escribas esto, el sistema lo llena]

... (repite Thought/Action/Action Input/Observation cuantas veces necesites)

Cuando tengas la respuesta final:
Thought: Tengo suficiente información para responder.
Final Answer: [Tu respuesta completa al usuario]

Importante:
- SIEMPRE empieza con Thought
- NO inventes Observations, espera el resultado real
- Usa SOLO las herramientas listadas

Pregunta: {question}

{agent_scratchpad}
"""
```

### Clase Agent

```python
# react/agent.py
"""Implementación de agente ReAct."""
import re
import logging
from typing import Dict, List, Optional, Callable
from dataclasses import dataclass

logger = logging.getLogger(__name__)


@dataclass
class Tool:
    """Definición de una herramienta."""
    name: str
    description: str
    function: Callable


@dataclass
class AgentStep:
    """Un paso del agente."""
    thought: str
    action: Optional[str] = None
    action_input: Optional[str] = None
    observation: Optional[str] = None
    is_final: bool = False
    final_answer: Optional[str] = None


class ReActAgent:
    """
    Agente que implementa el patrón ReAct.
    
    Alterna entre razonamiento y uso de herramientas
    hasta llegar a una respuesta final.
    """
    
    def __init__(
        self,
        llm,
        tools: List[Tool],
        max_iterations: int = 10
    ):
        self.llm = llm
        self.tools = {t.name: t for t in tools}
        self.max_iterations = max_iterations
    
    def _format_tools(self) -> str:
        """Formatea descripción de herramientas."""
        lines = []
        for name, tool in self.tools.items():
            lines.append(f"- {name}: {tool.description}")
        return "\n".join(lines)
    
    def _parse_output(self, text: str) -> AgentStep:
        """
        Parsea el output del LLM.
        
        Args:
            text: Output del modelo.
        
        Returns:
            AgentStep: Paso parseado.
        """
        # Buscar Final Answer
        if "Final Answer:" in text:
            final = text.split("Final Answer:")[-1].strip()
            return AgentStep(
                thought=text.split("Final Answer:")[0],
                is_final=True,
                final_answer=final
            )
        
        # Parsear Thought/Action/Action Input
        thought_match = re.search(r"Thought:(.*?)(?=Action:|$)", text, re.DOTALL)
        action_match = re.search(r"Action:(.*?)(?=Action Input:|$)", text, re.DOTALL)
        input_match = re.search(r"Action Input:(.*?)(?=Observation:|$)", text, re.DOTALL)
        
        return AgentStep(
            thought=thought_match.group(1).strip() if thought_match else "",
            action=action_match.group(1).strip() if action_match else None,
            action_input=input_match.group(1).strip() if input_match else None
        )
    
    def _execute_tool(self, name: str, input_str: str) -> str:
        """
        Ejecuta una herramienta.
        
        Args:
            name: Nombre de la herramienta.
            input_str: Input como string.
        
        Returns:
            str: Resultado de la herramienta.
        """
        if name not in self.tools:
            logger.warning(f"Tool not found: {name}")
            return f"Error: Tool '{name}' not found"
        
        tool = self.tools[name]
        logger.info(f"Executing tool: {name}")
        
        try:
            result = tool.function(input_str)
            return str(result)
        except Exception as e:
            logger.error(f"Tool error: {e}")
            return f"Error executing tool: {e}"
    
    def run(self, question: str) -> str:
        """
        Ejecuta el agente hasta obtener respuesta.
        
        Args:
            question: Pregunta del usuario.
        
        Returns:
            str: Respuesta final.
        """
        scratchpad = ""
        
        for i in range(self.max_iterations):
            logger.info(f"Iteration {i + 1}")
            
            # Construir prompt
            prompt = REACT_PROMPT.format(
                tools=self._format_tools(),
                question=question,
                agent_scratchpad=scratchpad
            )
            
            # Llamar al LLM
            response = self.llm.complete(prompt)
            
            # Parsear respuesta
            step = self._parse_output(response)
            
            # Si es respuesta final, retornar
            if step.is_final:
                logger.info("Final answer reached")
                return step.final_answer
            
            # Ejecutar herramienta
            if step.action:
                observation = self._execute_tool(
                    step.action,
                    step.action_input
                )
                step.observation = observation
            
            # Agregar al scratchpad
            scratchpad += f"\nThought: {step.thought}"
            if step.action:
                scratchpad += f"\nAction: {step.action}"
                scratchpad += f"\nAction Input: {step.action_input}"
                scratchpad += f"\nObservation: {step.observation}"
        
        logger.warning("Max iterations reached")
        return "Lo siento, no pude completar la tarea."
```

### Uso del Agente

```python
# react/example.py
"""Ejemplo de uso del agente ReAct."""
import logging
from react.agent import ReActAgent, Tool

logger = logging.getLogger(__name__)


# Definir herramientas
def search(query: str) -> str:
    """Busca información en internet."""
    # Simular búsqueda
    return f"Resultados para '{query}': ..."


def calculator(expression: str) -> str:
    """Evalúa expresión matemática."""
    try:
        result = eval(expression)
        return str(result)
    except Exception as e:
        return f"Error: {e}"


tools = [
    Tool(
        name="search",
        description="Busca información en internet. Input: query string.",
        function=search
    ),
    Tool(
        name="calculator",
        description="Calcula expresiones matemáticas. Input: expresión.",
        function=calculator
    )
]

# Crear agente
agent = ReActAgent(
    llm=my_llm,
    tools=tools,
    max_iterations=5
)

# Ejecutar
answer = agent.run("¿Cuántos kilómetros hay de Madrid a Barcelona?")
print(answer)
```

---

## Comparación con otros patrones

| Patrón | Razonamiento | Tools | Loop | Uso |
|--------|--------------|-------|------|-----|
| **ReAct** | Thought explícito | Sí | Sí | General |
| [[Chain of Thought]] | Paso a paso | No | No | Reasoning |
| **Act-only** | Implícito | Sí | Sí | Simple |
| **Reflexion** | + Self-critique | Sí | Sí | Mejora continua |

---

## Ventajas de ReAct

1. **Interpretable**: Thoughts muestran el razonamiento
2. **Flexible**: Cualquier combinación de tools
3. **Robusto**: Puede recuperarse de errores
4. **Debuggeable**: Fácil ver dónde falló

---

## Conceptos Relacionados

- [[Chain of Thought]] - Razonamiento sin tools
- [[Tool Use Patterns]] - Patrones de uso de herramientas
- [[Multi-Agent Systems]] - Múltiples agentes colaborando
- [[Self-Reflection Agents]] - Agentes que se auto-evalúan
- [[Prompt Engineering]] - Diseño de prompts
- [[AI Concepts]] - Índice principal

---

## Recursos

- [ReAct Paper (Yao et al., 2022)](https://arxiv.org/abs/2210.03629)
- [LangChain ReAct Agent](https://python.langchain.com/docs/modules/agents/agent_types/react)

---

*"Reasoning traces help the model induce, track, and update action plans as well as handle exceptions."*
