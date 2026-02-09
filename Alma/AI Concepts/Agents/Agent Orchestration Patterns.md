# Agent Orchestration Patterns 🎭

> Patrones para coordinar múltiples agentes.

---

## Patterns

```
┌─────────────────────────────────────────────────────────────────┐
│                 Agent Orchestration Patterns                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Sequential      │  Parallel      │  Hierarchical              │
│  ──────────      │  ─────────     │  ────────────              │
│  A → B → C       │  A ─┐          │  Supervisor                │
│                  │  B ─┤→ Merge   │  ├─ Worker A               │
│                  │  C ─┘          │  └─ Worker B               │
│                                                                  │
│  Router          │  Debate        │  Consensus                 │
│  ──────          │  ──────        │  ─────────                 │
│  Input → Agent X │  Pro vs Con    │  Vote on answer            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Supervisor Pattern

```python
class SupervisorAgent:
    def __init__(self, workers: dict):
        self.workers = workers
    
    async def orchestrate(self, task: str) -> str:
        # Decidir qué worker usar
        decision = await self.decide(task)
        
        worker = self.workers[decision.worker]
        result = await worker.execute(decision.subtask)
        
        # Evaluar y continuar o terminar
        if await self.should_continue(result):
            return await self.orchestrate(result)
        
        return result
    
    async def decide(self, task: str) -> Decision:
        prompt = f"""
        Available workers: {list(self.workers.keys())}
        Task: {task}
        
        Which worker should handle this and what subtask?
        """
        return await self.llm.generate(prompt, response_model=Decision)
```

---

## Router Pattern

```python
class RouterAgent:
    def __init__(self, routes: dict):
        self.routes = routes
    
    async def route(self, input: str) -> str:
        # Clasificar intent
        classification = await self.classify(input)
        
        # Rutear a agente específico
        agent = self.routes[classification.intent]
        return await agent.execute(input)
```

---

## Debate Pattern

```python
async def debate(topic: str, rounds: int = 3) -> str:
    pro_agent = Agent(system="Argue in favor")
    con_agent = Agent(system="Argue against")
    judge = Agent(system="Evaluate arguments")
    
    pro_args, con_args = [], []
    
    for _ in range(rounds):
        pro = await pro_agent.argue(topic, con_args)
        con = await con_agent.argue(topic, pro_args)
        pro_args.append(pro)
        con_args.append(con)
    
    return await judge.decide(pro_args, con_args)
```

---

## Conceptos Relacionados

- [[Multi-Agent Systems]] - Fundamentos
- [[LangGraph Multi-Agent]] - LangGraph
- [[Self-Reflection Agents]] - Mejora
- [[AI Concepts]] - Índice

---

*"The right pattern for the right problem."*
