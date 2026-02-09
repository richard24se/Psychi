# Guardrails AI 🛡️

> Validación y seguridad para outputs de LLM.

---

## Instalación

```bash
pip install guardrails-ai
guardrails hub install hub://guardrails/toxic_language
```

---

## Validación Básica

```python
from guardrails import Guard
from guardrails.hub import ToxicLanguage, ValidJSON


guard = Guard().use_many(
    ToxicLanguage(threshold=0.8, on_fail="exception"),
    ValidJSON(on_fail="reask")
)


response = guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4o",
    messages=[{"role": "user", "content": "Generate a JSON response"}]
)

print(response.validated_output)
```

---

## Custom Validator

```python
from guardrails.validators import Validator, register_validator


@register_validator(name="no-pii", data_type="string")
class NoPII(Validator):
    def validate(self, value: str, metadata: dict) -> str:
        import re
        
        # Check for email
        if re.search(r'\b[\w.-]+@[\w.-]+\.\w+\b', value):
            raise ValueError("PII detected: email")
        
        # Check for phone
        if re.search(r'\b\d{3}[-.]?\d{3}[-.]?\d{4}\b', value):
            raise ValueError("PII detected: phone")
        
        return value
```

---

## Structured Output

```python
from pydantic import BaseModel


class UserResponse(BaseModel):
    name: str
    age: int
    email: str


guard = Guard.from_pydantic(UserResponse)

response = guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4o",
    messages=[{"role": "user", "content": "Extract user info"}],
    max_reasks=3
)
```

---

## Conceptos Relacionados

- [[LLM Evaluation]] - Evaluación
- [[OWASP Top 10]] - Seguridad
- [[Prompt Engineering]] - Prompts seguros
- [[AI Concepts]] - Índice

---

*"Validate before you trust."*
