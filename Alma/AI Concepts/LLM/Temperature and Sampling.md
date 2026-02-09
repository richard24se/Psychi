# Temperature and Sampling 🌡️

> Controlar creatividad vs determinismo en LLMs.

---

## Temperature

```
┌─────────────────────────────────────────────────────────────────┐
│                     Temperature Effect                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Temp = 0    │  Temp = 0.7   │  Temp = 1.5                      │
│  ──────────  │  ───────────  │  ───────────                     │
│  Determinista│  Balanceado   │  Creativo                        │
│  Predecible  │  Natural      │  Random                          │
│  Repetitivo  │  Variado      │  Incoherente                     │
│                                                                  │
│  Casos de uso:                                                  │
│  • Código     • Chat         • Brainstorming                    │
│  • Extracción • Writing      • Stories                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Parámetros

```python
import openai


response = openai.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Write a poem"}],
    
    # Control de sampling
    temperature=0.7,    # Creatividad (0-2)
    top_p=0.9,          # Nucleus sampling
    frequency_penalty=0.5,  # Penaliza repetición
    presence_penalty=0.5,   # Fomenta nuevos temas
    
    # Otros
    max_tokens=500,
    stop=["\n\n"]
)
```

---

## Top-p (Nucleus Sampling)

```python
# top_p = 0.9 significa:
# Considerar tokens que sumen 90% de probabilidad

# Más restrictivo que temperature
# top_p=0.1 → muy determinista
# top_p=0.9 → más variado
```

---

## Recomendaciones

| Tarea | Temperature | Top-p |
|-------|-------------|-------|
| Code generation | 0 - 0.2 | 0.1 |
| Data extraction | 0 | 1.0 |
| Chat | 0.5 - 0.7 | 0.9 |
| Creative writing | 0.8 - 1.2 | 0.95 |

---

## Conceptos Relacionados

- [[How LLMs Work]] - Fundamentos
- [[Prompt Engineering]] - Prompts
- [[OpenAI SDK]] - Parameters
- [[AI Concepts]] - Índice

---

*"Temperature: the creativity dial."*
