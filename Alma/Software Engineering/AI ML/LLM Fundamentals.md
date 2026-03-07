# LLM Fundamentals 🧠

> Large Language Models: conceptos, tokenización, y prompting.

---

## Conceptos

| Concepto | Descripción |
|----------|-------------|
| **Token** | Unidad de texto (~4 chars en inglés) |
| **Context window** | Máximo tokens de entrada |
| **Temperature** | Creatividad (0=determinístico, 1=creativo) |
| **Top-p** | Nucleus sampling |
| **Fine-tuning** | Entrenar en datos específicos |
| **RLHF** | Reinforcement Learning from Human Feedback |

---

## OpenAI API

```python
from openai import OpenAI

client = OpenAI(api_key=os.environ['OPENAI_API_KEY'])

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Explain microservices in 3 sentences."},
    ],
    temperature=0.7,
    max_tokens=500,
)

print(response.choices[0].message.content)
```

---

## Prompt Engineering

| Técnica | Descripción |
|---------|-------------|
| **Few-shot** | Dar ejemplos en el prompt |
| **Chain of Thought** | "Think step by step" |
| **Role prompting** | "You are an expert in..." |
| **Output format** | "Respond in JSON format" |

---

## Conceptos Relacionados

- [[RAG Architecture]] - RAG
- [[LangChain Framework]] - LangChain
- [[Vector Databases]] - Vector DBs
- [[ML Model Serving]] - Serving

---

*"LLMs: the new interface to computing."*
