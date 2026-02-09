# LLM Evaluation 📊

> Métricas y técnicas para evaluar modelos de lenguaje.

---

## Métricas

| Métrica | Uso | Rango |
|---------|-----|-------|
| **BLEU** | Traducción | 0-1 |
| **ROUGE** | Resumen | 0-1 |
| **Perplexity** | Fluencia | Lower better |
| **BERTScore** | Similitud semántica | 0-1 |

---

## Evaluation Framework

```python
from dataclasses import dataclass
from typing import List, Callable


@dataclass
class EvalCase:
    input: str
    expected: str
    metadata: dict = None


@dataclass
class EvalResult:
    case: EvalCase
    output: str
    score: float
    passed: bool


class Evaluator:
    def __init__(self, llm_func: Callable):
        self.llm = llm_func
        self.results: List[EvalResult] = []
    
    async def evaluate(self, cases: List[EvalCase], scorer: Callable) -> dict:
        for case in cases:
            output = await self.llm(case.input)
            score = scorer(output, case.expected)
            
            self.results.append(EvalResult(
                case=case,
                output=output,
                score=score,
                passed=score >= 0.8
            ))
        
        return self._summary()
    
    def _summary(self) -> dict:
        passed = sum(1 for r in self.results if r.passed)
        return {
            "total": len(self.results),
            "passed": passed,
            "pass_rate": passed / len(self.results),
            "avg_score": sum(r.score for r in self.results) / len(self.results)
        }
```

---

## LLM-as-Judge

```python
async def llm_judge(output: str, expected: str, criteria: str) -> float:
    """Usa LLM para evaluar respuesta."""
    prompt = f"""
    Evaluate this response against the criteria.
    
    Response: {output}
    Expected: {expected}
    Criteria: {criteria}
    
    Score from 0-10:
    """
    
    score_text = await llm(prompt)
    return float(score_text.strip()) / 10
```

---

## Conceptos Relacionados

- [[RAG Evaluation]] - Eval de RAG
- [[A/B Testing for ML]] - Experimentación
- [[Prompt Engineering]] - Mejora de prompts
- [[AI Concepts]] - Índice

---

*"Measure what matters."*
