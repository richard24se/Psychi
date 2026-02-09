# Prompt Testing 🧪

> Testear y validar prompts sistemáticamente.

---

## Framework

```python
from dataclasses import dataclass
from typing import Callable


@dataclass
class PromptTestCase:
    name: str
    input: str
    expected_contains: list[str] = None
    expected_not_contains: list[str] = None
    validator: Callable[[str], bool] = None


class PromptTester:
    def __init__(self, prompt_template: str, llm):
        self.template = prompt_template
        self.llm = llm
    
    async def run_tests(self, cases: list[PromptTestCase]) -> dict:
        results = []
        
        for case in cases:
            output = await self.llm.generate(
                self.template.format(input=case.input)
            )
            
            passed = self._evaluate(case, output)
            results.append({
                "name": case.name,
                "passed": passed,
                "output": output
            })
        
        return {
            "total": len(cases),
            "passed": sum(1 for r in results if r["passed"]),
            "results": results
        }
```

---

## Test Cases

```python
test_cases = [
    PromptTestCase(
        name="basic_classification",
        input="I love this product!",
        expected_contains=["positive"]
    ),
    PromptTestCase(
        name="negative_case",
        input="Terrible experience",
        expected_contains=["negative"],
        expected_not_contains=["positive"]
    ),
    PromptTestCase(
        name="json_format",
        input="Analyze this",
        validator=lambda x: is_valid_json(x)
    )
]
```

---

## Regression Testing

```python
async def regression_test():
    # Ejecutar con nuevo prompt
    new_results = await tester.run_tests(test_cases)
    
    # Comparar con baseline
    baseline = load_baseline()
    
    regressions = []
    for new, base in zip(new_results["results"], baseline):
        if base["passed"] and not new["passed"]:
            regressions.append(new["name"])
    
    return regressions
```

---

## Conceptos Relacionados

- [[Prompt Engineering]] - Prompting
- [[LLM Evaluation]] - Evaluation
- [[Pytest Advanced]] - Testing
- [[AI Concepts]] - Índice

---

*"Test prompts like code."*
