# OpenAI SDK 🤖

> SDK oficial de OpenAI para Python.

---

## Instalación

```bash
pip install openai
```

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
```

---

## Chat Completions

```python
# chat.py
"""Chat completions con OpenAI."""
from openai import OpenAI
import logging

logger = logging.getLogger(__name__)
client = OpenAI()


def chat(messages: list[dict]) -> str:
    """Genera respuesta de chat."""
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=messages,
        temperature=0.7,
        max_tokens=1000,
    )
    
    return response.choices[0].message.content


# Uso
result = chat([
    {"role": "system", "content": "Eres un asistente útil."},
    {"role": "user", "content": "¿Cómo funciona AsyncIO?"}
])
print(result)
```

---

## Streaming

```python
# streaming.py
"""Streaming responses."""

def chat_stream(messages: list[dict]):
    """Genera respuesta en streaming."""
    stream = client.chat.completions.create(
        model="gpt-4o",
        messages=messages,
        stream=True,
    )
    
    for chunk in stream:
        if chunk.choices[0].delta.content:
            yield chunk.choices[0].delta.content


# Uso
for text in chat_stream([{"role": "user", "content": "Hola"}]):
    print(text, end="", flush=True)
```

---

## Function Calling

```python
# functions.py
"""Function calling."""
import json

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Get weather for a location",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {"type": "string", "description": "City name"},
                    "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
                },
                "required": ["location"]
            }
        }
    }
]


def run_with_tools(user_message: str):
    """Ejecuta chat con herramientas."""
    messages = [{"role": "user", "content": user_message}]
    
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=messages,
        tools=tools,
        tool_choice="auto",
    )
    
    message = response.choices[0].message
    
    if message.tool_calls:
        for tool_call in message.tool_calls:
            name = tool_call.function.name
            args = json.loads(tool_call.function.arguments)
            logger.info(f"Calling {name} with {args}")
            
            # Ejecutar función y agregar resultado
            result = execute_function(name, args)
            messages.append(message)
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": json.dumps(result)
            })
        
        # Segunda llamada con resultados
        return client.chat.completions.create(
            model="gpt-4o",
            messages=messages
        )
    
    return response
```

---

## Embeddings

```python
# embeddings.py
"""Embeddings con OpenAI."""

def get_embedding(text: str) -> list[float]:
    """Genera embedding para texto."""
    response = client.embeddings.create(
        model="text-embedding-3-small",
        input=text
    )
    return response.data[0].embedding


# Batch
def get_embeddings(texts: list[str]) -> list[list[float]]:
    """Genera embeddings en batch."""
    response = client.embeddings.create(
        model="text-embedding-3-small",
        input=texts
    )
    return [d.embedding for d in response.data]
```

---

## Structured Outputs

```python
# structured.py
"""Structured outputs con Pydantic."""
from pydantic import BaseModel


class UserExtraction(BaseModel):
    name: str
    age: int
    email: str


response = client.beta.chat.completions.parse(
    model="gpt-4o",
    messages=[
        {"role": "user", "content": "John es un dev de 25 años, john@mail.com"}
    ],
    response_format=UserExtraction,
)

user = response.choices[0].message.parsed
print(user.name, user.age, user.email)
```

---

## Conceptos Relacionados

- [[Azure OpenAI SDK]] - OpenAI en Azure
- [[Google GenAI SDK]] - Gemini API
- [[Tool Use Patterns]] - Function calling
- [[AI Concepts]] - Índice principal

---

*"OpenAI: The standard for large language models."*
