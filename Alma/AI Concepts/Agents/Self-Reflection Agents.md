# Self-Reflection Agents 🪞

> Agentes que evalúan y mejoran su propio output.

---

## Concepto

```
┌─────────────────────────────────────────────────────────────────┐
│                   Self-Reflection Loop                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Task ──→ Generate ──→ Reflect ──→ Improve ──→ Final           │
│                ↑                       │                        │
│                └───────────────────────┘                        │
│                      (iterate)                                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Implementación

```python
class ReflectiveAgent:
    def __init__(self, llm_client, max_iterations: int = 3):
        self.llm = llm_client
        self.max_iterations = max_iterations
    
    async def solve(self, task: str) -> str:
        response = await self._generate(task)
        
        for i in range(self.max_iterations):
            # Reflect on the response
            critique = await self._reflect(task, response)
            
            # Check if good enough
            if "SATISFIED" in critique:
                break
            
            # Improve based on reflection
            response = await self._improve(task, response, critique)
        
        return response
    
    async def _generate(self, task: str) -> str:
        return await self.llm.generate(f"Task: {task}\nProvide your best response:")
    
    async def _reflect(self, task: str, response: str) -> str:
        prompt = f"""
        Task: {task}
        Response: {response}
        
        Critically analyze this response:
        1. What are its strengths?
        2. What are its weaknesses?
        3. How could it be improved?
        
        If the response is excellent, say "SATISFIED".
        """
        return await self.llm.generate(prompt)
    
    async def _improve(self, task: str, response: str, critique: str) -> str:
        prompt = f"""
        Task: {task}
        Previous response: {response}
        Critique: {critique}
        
        Provide an improved response addressing the critique:
        """
        return await self.llm.generate(prompt)
```

---

## Con Criterios

```python
CRITERIA = """
- Accuracy: Is the information correct?
- Completeness: Are all aspects covered?
- Clarity: Is it easy to understand?
- Actionable: Can the user act on this?
"""

async def reflect_with_criteria(task: str, response: str) -> str:
    prompt = f"""
    Evaluate this response against criteria:
    {CRITERIA}
    
    Task: {task}
    Response: {response}
    
    Score each criterion 1-10 and explain.
    """
    return await llm.generate(prompt)
```

---

## Conceptos Relacionados

- [[Chain of Thought]] - Reasoning
- [[LLM Evaluation]] - Evaluation
- [[Multi-Agent Systems]] - Colaboración
- [[AI Concepts]] - Índice

---

*"The best answers come from self-critique."*
