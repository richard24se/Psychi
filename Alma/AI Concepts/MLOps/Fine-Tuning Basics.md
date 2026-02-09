# Fine-Tuning Basics 🎯

> Personalizar LLMs para tareas específicas.

---

## Cuándo Fine-Tune

```
┌─────────────────────────────────────────────────────────────────┐
│                    When to Fine-Tune                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ✅ Fine-tune when:           │  ❌ Don't fine-tune when:       │
│  • Specific format needed     │  • Few examples                 │
│  • Domain expertise           │  • Prompt works well            │
│  • Consistent style           │  • Need flexibility             │
│  • Reduce prompt length       │  • Knowledge updates often      │
│  • Cost optimization          │  • RAG is sufficient            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## OpenAI Fine-Tuning

```python
import openai


# 1. Prepare data (JSONL)
# {"messages": [{"role": "user", "content": "..."}, {"role": "assistant", "content": "..."}]}

# 2. Upload file
file = openai.files.create(
    file=open("training.jsonl", "rb"),
    purpose="fine-tune"
)

# 3. Create fine-tune job
job = openai.fine_tuning.jobs.create(
    training_file=file.id,
    model="gpt-3.5-turbo",
    hyperparameters={
        "n_epochs": 3,
        "batch_size": 4,
        "learning_rate_multiplier": 1.0
    }
)

# 4. Check status
status = openai.fine_tuning.jobs.retrieve(job.id)
print(status.status)  # "running", "succeeded"

# 5. Use fine-tuned model
response = openai.chat.completions.create(
    model=status.fine_tuned_model,  # ft:gpt-3.5-turbo:org::xxx
    messages=[...]
)
```

---

## Data Format

```json
{"messages": [
  {"role": "system", "content": "You are a helpful medical assistant"},
  {"role": "user", "content": "What are symptoms of flu?"},
  {"role": "assistant", "content": "Common flu symptoms include..."}
]}
```

---

## Best Practices

- Mínimo 50-100 ejemplos de calidad
- Consistencia en formato
- Ejemplos diversos
- Validar antes de entrenar

---

## Conceptos Relacionados

- [[LoRA Fine-Tuning]] - Efficient tuning
- [[Prompt Engineering]] - Alternative
- [[RAG - Retrieval Augmented Generation]] - Knowledge
- [[AI Concepts]] - Índice

---

*"Teach the model your task."*
