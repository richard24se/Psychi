# LiteLLM 🔄

> Unified API para múltiples LLM providers.

---

## Instalación

```bash
pip install litellm
```

---

## Uso Básico

```python
# litellm_basic.py
"""LiteLLM para múltiples providers."""
from litellm import completion
import os
import logging

logger = logging.getLogger(__name__)


# Mismo código, diferentes modelos
response = completion(
    model="gpt-4o",  # OpenAI
    messages=[{"role": "user", "content": "Hello!"}]
)

response = completion(
    model="claude-3-sonnet-20240229",  # Anthropic
    messages=[{"role": "user", "content": "Hello!"}]
)

response = completion(
    model="gemini/gemini-1.5-flash",  # Google
    messages=[{"role": "user", "content": "Hello!"}]
)

response = completion(
    model="ollama/llama3",  # Local Ollama
    messages=[{"role": "user", "content": "Hello!"}]
)
```

---

## Router y Fallbacks

```python
# router.py
"""Router con fallbacks y balanceo."""
from litellm import Router

router = Router(
    model_list=[
        {
            "model_name": "main",
            "litellm_params": {
                "model": "gpt-4o",
                "api_key": os.getenv("OPENAI_API_KEY"),
            }
        },
        {
            "model_name": "main",  # Mismo nombre = balanceo
            "litellm_params": {
                "model": "claude-3-sonnet-20240229",
                "api_key": os.getenv("ANTHROPIC_API_KEY"),
            }
        },
    ],
    fallbacks=[
        {"main": ["gpt-4o-mini"]}  # Fallback si falla
    ],
    routing_strategy="simple-shuffle"
)


# Usa el mejor disponible automáticamente
response = await router.acompletion(
    model="main",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

---

## Streaming

```python
# streaming.py
"""Streaming con LiteLLM."""
from litellm import completion


async def stream_response(prompt: str):
    """Stream response de cualquier provider."""
    response = completion(
        model="gpt-4o",
        messages=[{"role": "user", "content": prompt}],
        stream=True
    )
    
    for chunk in response:
        content = chunk.choices[0].delta.content
        if content:
            yield content


# Async streaming
from litellm import acompletion


async def async_stream(prompt: str):
    response = await acompletion(
        model="gpt-4o",
        messages=[{"role": "user", "content": prompt}],
        stream=True
    )
    
    async for chunk in response:
        if chunk.choices[0].delta.content:
            yield chunk.choices[0].delta.content
```

---

## Budgets y Callbacks

```python
# callbacks.py
"""Tracking de costos y callbacks."""
from litellm import completion
import litellm

# Callback para tracking
def track_usage(kwargs, completion_response, start_time, end_time):
    logger.info(f"Model: {kwargs['model']}")
    logger.info(f"Tokens: {completion_response.usage}")
    logger.info(f"Cost: ${litellm.completion_cost(completion_response)}")

litellm.success_callback = [track_usage]


# Rate limiting
litellm.set_callbacks({
    "max_budget": 100.0,  # $100 max
    "duration": "monthly"
})
```

---

## Config YAML

```yaml
# litellm_config.yaml
model_list:
  - model_name: "main"
    litellm_params:
      model: "gpt-4o"
      api_key: "os.environ/OPENAI_API_KEY"
      
  - model_name: "cheap"
    litellm_params:
      model: "gpt-4o-mini"
      
router_settings:
  routing_strategy: "least-busy"
  num_retries: 3
```

---

## Conceptos Relacionados

- [[OpenAI SDK]] - SDK directo
- [[Azure OpenAI SDK]] - Azure específico
- [[Google GenAI SDK]] - Gemini específico
- [[AI Concepts]] - Índice principal

---

*"One API to rule them all."*
