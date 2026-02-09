# Prompt Templates 📝

> Plantillas reutilizables para prompts.

---

## Jinja2

```python
from jinja2 import Template


template = Template("""
You are a {{ role }}.

{% if context %}
Context:
{{ context }}
{% endif %}

Task: {{ task }}

{% for example in examples %}
Example {{ loop.index }}:
Input: {{ example.input }}
Output: {{ example.output }}
{% endfor %}

Now process:
Input: {{ user_input }}
""")

prompt = template.render(
    role="helpful assistant",
    context="User is a developer",
    task="Explain code",
    examples=[...],
    user_input=user_query
)
```

---

## LangChain

```python
from langchain.prompts import PromptTemplate, ChatPromptTemplate


# Simple
prompt = PromptTemplate.from_template(
    "Translate '{text}' to {language}"
)
formatted = prompt.format(text="Hello", language="Spanish")

# Chat
chat_prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a {role}"),
    ("user", "{question}")
])
```

---

## Dataclass Templates

```python
from dataclasses import dataclass


@dataclass
class PromptConfig:
    role: str
    task: str
    format: str = "JSON"
    
    def render(self) -> str:
        return f"""
You are {self.role}.

Task: {self.task}

Output format: {self.format}
"""


config = PromptConfig(role="analyst", task="Summarize data")
prompt = config.render()
```

---

## Best Practices

- Versionar templates
- Separar data de instrucciones
- Validar inputs
- Testear con casos edge

---

## Conceptos Relacionados

- [[System Prompts]] - System prompts
- [[Few-Shot Prompting]] - Examples
- [[Prompt Engineering]] - Prompting
- [[AI Concepts]] - Índice

---

*"Reusable prompts are maintainable prompts."*
