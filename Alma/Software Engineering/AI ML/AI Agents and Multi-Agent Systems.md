# AI Agents and Multi-Agent Systems 🤖

> Agentes autónomos y sistemas multi-agente con LLMs.

---

## Agente Básico

```python
class Agent:
    def __init__(self, llm, tools, system_prompt):
        self.llm = llm
        self.tools = {t.name: t for t in tools}
        self.system_prompt = system_prompt
    
    def run(self, query: str) -> str:
        messages = [{"role": "system", "content": self.system_prompt}]
        messages.append({"role": "user", "content": query})
        
        while True:
            response = self.llm.chat(messages, tools=self.tools)
            if response.tool_calls:
                for call in response.tool_calls:
                    result = self.tools[call.name].execute(**call.args)
                    messages.append({"role": "tool", "content": result})
            else:
                return response.content
```

---

## Multi-Agent Patterns

| Patrón | Descripción |
|--------|-------------|
| **Sequential** | A → B → C |
| **Parallel** | A → [B, C, D] → E |
| **Supervisor** | Orchestrator assigns tasks |
| **Debate** | Agents discuss to consensus |
| **Hierarchical** | Manager → sub-agents |

---

## Frameworks

| Framework | Enfoque |
|-----------|---------|
| LangGraph | Graph-based orchestration |
| CrewAI | Role-based agents |
| AutoGen | Conversational agents |
| Google ADK | Agent Development Kit |

---

## Conceptos Relacionados

- [[LangChain Framework]] - LangChain
- [[LLM Fundamentals]] - LLMs
- [[RAG Architecture]] - RAG

---

*"Agents: from chat to action."*
