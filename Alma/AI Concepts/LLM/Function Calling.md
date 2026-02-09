# Function Calling 📞

> LLMs ejecutando funciones externas.

---

## OpenAI

```python
import openai
import json


tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Get the current weather for a location",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "City name"
                    },
                    "unit": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"]
                    }
                },
                "required": ["location"]
            }
        }
    }
]


def get_weather(location: str, unit: str = "celsius") -> dict:
    # Implementación real
    return {"temp": 22, "condition": "sunny"}


response = openai.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "What's the weather in Lima?"}],
    tools=tools,
    tool_choice="auto"
)

# Check if function call
if response.choices[0].message.tool_calls:
    call = response.choices[0].message.tool_calls[0]
    args = json.loads(call.function.arguments)
    
    result = get_weather(**args)
    
    # Continue conversation with result
    messages.append(response.choices[0].message)
    messages.append({
        "role": "tool",
        "tool_call_id": call.id,
        "content": json.dumps(result)
    })
```

---

## Pydantic Tools

```python
from pydantic import BaseModel


class WeatherParams(BaseModel):
    location: str
    unit: str = "celsius"


def tool_from_pydantic(model: type[BaseModel], name: str, description: str):
    return {
        "type": "function",
        "function": {
            "name": name,
            "description": description,
            "parameters": model.model_json_schema()
        }
    }
```

---

## Parallel Calls

```python
# GPT-4 puede llamar múltiples funciones
response.choices[0].message.tool_calls
# [ToolCall(get_weather, "Lima"), ToolCall(get_weather, "Tokyo")]
```

---

## Conceptos Relacionados

- [[Tool Use Patterns]] - Patrones
- [[OpenAI SDK]] - SDK
- [[Structured Outputs]] - JSON
- [[AI Concepts]] - Índice

---

*"Give LLMs the tools they need."*
