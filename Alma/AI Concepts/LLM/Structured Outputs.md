# Structured Outputs 📋

> Obtener respuestas en formato específico de LLMs.

---

## JSON Mode (OpenAI)

```python
import openai
from pydantic import BaseModel


class User(BaseModel):
    name: str
    age: int
    email: str


response = openai.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": "Extract user info as JSON"},
        {"role": "user", "content": "John Smith is 30 years old, email: john@example.com"}
    ],
    response_format={"type": "json_object"}
)

data = json.loads(response.choices[0].message.content)
user = User(**data)
```

---

## Structured Outputs (OpenAI)

```python
# Nueva API con schema
response = openai.beta.chat.completions.parse(
    model="gpt-4o-2024-08-06",
    messages=[{"role": "user", "content": "Extract: John is 30"}],
    response_format=User  # Pydantic model
)

user: User = response.choices[0].message.parsed
```

---

## Gemini

```python
import google.generativeai as genai


model = genai.GenerativeModel("gemini-2.0-flash")

schema = {
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "age": {"type": "integer"}
    },
    "required": ["name", "age"]
}

response = model.generate_content(
    "Extract: John is 30",
    generation_config={"response_mime_type": "application/json", "response_schema": schema}
)
```

---

## Instructor

```python
import instructor
import openai


client = instructor.patch(openai.OpenAI())


user = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "John Smith is 30"}],
    response_model=User  # Automático con retry
)
```

---

## Conceptos Relacionados

- [[Pydantic Deep Dive]] - Validación
- [[Tool Use Patterns]] - Function calling
- [[Guardrails AI]] - Validación
- [[AI Concepts]] - Índice

---

*"Get exactly what you need."*
