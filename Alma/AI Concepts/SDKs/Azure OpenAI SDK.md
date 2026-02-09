# Azure OpenAI SDK 🔵

> SDK de Microsoft para modelos OpenAI en Azure.

---

## Instalación y Configuración

```bash
pip install openai
```

```python
# config.py
"""Configuración de Azure OpenAI."""
import os
from openai import AzureOpenAI

def get_client() -> AzureOpenAI:
    """Crea cliente de Azure OpenAI."""
    return AzureOpenAI(
        azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT"),
        api_key=os.getenv("AZURE_OPENAI_API_KEY"),
        api_version="2024-02-15-preview"
    )
```

---

## Chat Completions

```python
# chat.py
"""Chat completions con Azure OpenAI."""
from openai import AzureOpenAI

def chat(client: AzureOpenAI, messages: list, deployment: str) -> str:
    """Genera respuesta de chat."""
    response = client.chat.completions.create(
        model=deployment,
        messages=messages,
        temperature=0.7,
        max_tokens=1000
    )
    return response.choices[0].message.content

# Uso
client = get_client()
messages = [
    {"role": "system", "content": "Eres un experto en Python."},
    {"role": "user", "content": "¿Qué es asyncio?"}
]
print(chat(client, messages, "gpt-4o"))
```

---

## Function Calling

```python
# function_calling.py
"""Function calling con Azure OpenAI."""
import json

tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Obtiene el clima de una ciudad",
        "parameters": {
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"]
        }
    }
}]

def get_weather(city: str) -> dict:
    return {"city": city, "temp": 22, "condition": "sunny"}

def chat_with_tools(client, deployment: str, message: str) -> str:
    """Chat con function calling."""
    messages = [{"role": "user", "content": message}]
    
    response = client.chat.completions.create(
        model=deployment, messages=messages,
        tools=tools, tool_choice="auto"
    )
    
    msg = response.choices[0].message
    if not msg.tool_calls:
        return msg.content
    
    messages.append(msg)
    for tc in msg.tool_calls:
        result = get_weather(**json.loads(tc.function.arguments))
        messages.append({"role": "tool", "tool_call_id": tc.id, "content": json.dumps(result)})
    
    return client.chat.completions.create(model=deployment, messages=messages).choices[0].message.content
```

---

## Streaming y Embeddings

```python
# streaming.py
def stream_chat(client, deployment: str, messages: list):
    """Streaming de respuestas."""
    for chunk in client.chat.completions.create(model=deployment, messages=messages, stream=True):
        if chunk.choices and chunk.choices[0].delta.content:
            yield chunk.choices[0].delta.content

# embeddings.py
def get_embedding(client, text: str, deployment: str = "text-embedding-ada-002") -> list:
    """Genera embedding."""
    return client.embeddings.create(model=deployment, input=text).data[0].embedding
```

---

## Async Client

```python
# async_client.py
import asyncio
from openai import AsyncAzureOpenAI

async def async_chat(client: AsyncAzureOpenAI, messages: list, deployment: str) -> str:
    response = await client.chat.completions.create(model=deployment, messages=messages)
    return response.choices[0].message.content

async def process_batch(prompts: list) -> list:
    """Procesa prompts concurrentemente."""
    client = AsyncAzureOpenAI(...)
    tasks = [async_chat(client, [{"role": "user", "content": p}], "gpt-4o") for p in prompts]
    return await asyncio.gather(*tasks)
```

---

## Conceptos Relacionados

- [[Google GenAI SDK]] - Alternativa con Gemini
- [[Tool Use Patterns]] - Function calling
- [[AI Concepts]] - Índice principal

---

*"Enterprise-grade AI with Azure OpenAI."*
