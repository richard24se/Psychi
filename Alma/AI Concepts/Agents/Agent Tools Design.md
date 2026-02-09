# Agent Tools Design 🛠️

> Diseñar herramientas para agentes AI.

---

## Estructura

```python
from pydantic import BaseModel, Field
from typing import Callable


class Tool(BaseModel):
    name: str
    description: str
    parameters: dict  # JSON Schema
    function: Callable
    
    def to_openai_format(self) -> dict:
        return {
            "type": "function",
            "function": {
                "name": self.name,
                "description": self.description,
                "parameters": self.parameters
            }
        }
```

---

## Diseño de Tools

```python
# ✅ Buen diseño
class SearchWebTool(BaseModel):
    """Search the web for current information."""
    query: str = Field(description="Search query")
    max_results: int = Field(5, description="Max results", ge=1, le=10)


# ❌ Mal diseño
class DoEverythingTool(BaseModel):
    """Does everything."""  # Muy vago
    action: str  # Sin descripción
```

---

## Best Practices

```
┌─────────────────────────────────────────────────────────────────┐
│                Tool Design Best Practices                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ✅ DO                        │  ❌ DON'T                        │
│  ────                         │  ────────                        │
│  Clear, specific descriptions │  Vague descriptions             │
│  Typed parameters             │  Generic "args" dict            │
│  Validation                   │  Accept any input               │
│  Error handling               │  Crash on bad input             │
│  Single responsibility        │  God tools                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tool Registry

```python
class ToolRegistry:
    def __init__(self):
        self.tools: dict[str, Tool] = {}
    
    def register(self, tool: Tool):
        self.tools[tool.name] = tool
    
    def execute(self, name: str, args: dict):
        tool = self.tools.get(name)
        if not tool:
            raise ValueError(f"Tool {name} not found")
        
        return tool.function(**args)
```

---

## Conceptos Relacionados

- [[Function Calling]] - OpenAI
- [[ReAct Pattern]] - Agent loop
- [[ADK Tools]] - Google ADK
- [[AI Concepts]] - Índice

---

*"Good tools make good agents."*
