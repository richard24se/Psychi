# Tree of Thoughts 🌳

> Exploración estructurada de razonamiento.

---

## Concepto

```
┌─────────────────────────────────────────────────────────────────┐
│                      Tree of Thoughts                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                        Problem                                   │
│                           │                                      │
│              ┌────────────┼────────────┐                        │
│              ▼            ▼            ▼                        │
│          Thought 1    Thought 2    Thought 3                    │
│          (score:8)    (score:3)    (score:7)                    │
│              │                         │                        │
│         ┌────┴────┐               ┌────┴────┐                   │
│         ▼         ▼               ▼         ▼                   │
│       T1.1      T1.2            T3.1      T3.2                  │
│      (best)   (score:6)        (score:9)  (score:5)             │
│                                   │                              │
│                              Final Answer                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Implementación

```python
from typing import List, Tuple
import heapq


class TreeOfThoughts:
    def __init__(self, llm_client, evaluator, breadth: int = 3, depth: int = 3):
        self.llm = llm_client
        self.evaluator = evaluator
        self.breadth = breadth
        self.depth = depth
    
    async def solve(self, problem: str) -> str:
        # BFS con beam search
        beam = [(0, "", problem)]  # (score, path, state)
        
        for level in range(self.depth):
            candidates = []
            
            for score, path, state in beam:
                # Generar pensamientos
                thoughts = await self._generate_thoughts(state)
                
                for thought in thoughts:
                    new_state = f"{state}\n{thought}"
                    thought_score = await self._evaluate(new_state)
                    candidates.append((thought_score, f"{path}->{thought}", new_state))
            
            # Keep best candidates (beam)
            beam = heapq.nlargest(self.breadth, candidates, key=lambda x: x[0])
        
        # Return best solution
        return beam[0][2]
    
    async def _generate_thoughts(self, state: str) -> List[str]:
        prompt = f"""
        Problem state: {state}
        
        Generate {self.breadth} different approaches to continue solving this.
        """
        response = await self.llm.generate(prompt)
        return self._parse_thoughts(response)
    
    async def _evaluate(self, state: str) -> float:
        prompt = f"Rate this solution approach 1-10:\n{state}"
        return float(await self.llm.generate(prompt))
```

---

## Conceptos Relacionados

- [[Chain of Thought]] - CoT
- [[ReAct Pattern]] - Agents
- [[Planning and Reasoning]] - Planning
- [[AI Concepts]] - Índice

---

*"Explore multiple paths to find the best solution."*
