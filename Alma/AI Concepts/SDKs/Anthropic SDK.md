# Anthropic SDK 🧠

> SDK oficial de Claude/Anthropic.

---

## Instalación

```bash
pip install anthropic
```

---

## Chat

```python
import anthropic
import os

client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))


def chat(prompt: str) -> str:
    message = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=1024,
        messages=[
            {"role": "user", "content": prompt}
        ]
    )
    return message.content[0].text


# Con system prompt
def chat_with_system(system: str, user: str) -> str:
    message = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=1024,
        system=system,
        messages=[{"role": "user", "content": user}]
    )
    return message.content[0].text
```

---

## Streaming

```python
with client.messages.stream(
    model="claude-3-5-sonnet-20241022",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

---

## Tool Use

```python
tools = [
    {
        "name": "get_weather",
        "description": "Get weather for a location",
        "input_schema": {
            "type": "object",
            "properties": {
                "location": {"type": "string"}
            },
            "required": ["location"]
        }
    }
]

response = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=1024,
    tools=tools,
    messages=[{"role": "user", "content": "What's the weather in Lima?"}]
)
```

---

## Conceptos Relacionados

- [[OpenAI SDK]] - OpenAI
- [[Google GenAI SDK]] - Gemini
- [[LiteLLM]] - Unified API
- [[AI Concepts]] - Índice

---

*"Claude: AI that helps."*
