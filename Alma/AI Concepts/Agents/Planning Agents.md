# Planning Agents 📋

> Agentes que planifican antes de actuar.

---

## Concepto

```
┌─────────────────────────────────────────────────────────────────┐
│                   Planning Agent Flow                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Goal ──→ Plan ──→ Execute Step 1 ──→ Evaluate ──→ Continue?   │
│            │                              │                      │
│            └──────── Replan ←─────────────┘                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Plan-and-Execute

```python
class PlanningAgent:
    async def run(self, goal: str) -> str:
        # 1. Create plan
        plan = await self.create_plan(goal)
        
        results = []
        for i, step in enumerate(plan.steps):
            # 2. Execute step
            result = await self.execute_step(step)
            results.append(result)
            
            # 3. Evaluate: should we replan?
            if await self.should_replan(goal, plan, results):
                plan = await self.replan(goal, plan, results)
        
        # 4. Synthesize final answer
        return await self.synthesize(goal, results)
    
    async def create_plan(self, goal: str) -> Plan:
        prompt = f"""
Create a step-by-step plan to achieve:
{goal}

Output as JSON:
{{"steps": ["step 1", "step 2", ...]}}
"""
        return Plan(**await self.llm.generate(prompt))
```

---

## ADK Planning

```python
from google.adk.agents import Agent


planner = Agent(
    name="planner",
    model="gemini-2.0-flash",
    instruction="""
You are a planning agent. Given a goal:
1. Break it into steps
2. Assign each step to the appropriate sub-agent
3. Execute and coordinate
"""
)
```

---

## Conceptos Relacionados

- [[ReAct Pattern]] - Reasoning
- [[Agent Orchestration Patterns]] - Orchestration
- [[Tree of Thoughts]] - Complex reasoning
- [[AI Concepts]] - Índice

---

*"Think, plan, then act."*
