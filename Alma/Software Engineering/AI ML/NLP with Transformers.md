# NLP with Transformers 📝

> Procesamiento de lenguaje natural con Transformers.

---

## HuggingFace Pipeline

```python
from transformers import pipeline

# Sentiment
classifier = pipeline("sentiment-analysis")
result = classifier("I love this product!")
# [{'label': 'POSITIVE', 'score': 0.9998}]

# NER
ner = pipeline("ner", grouped_entities=True)
result = ner("Richard works at Google in Lima.")
# [{'entity_group': 'PER', 'word': 'Richard'}, ...]

# Summarization
summarizer = pipeline("summarization")
summary = summarizer(long_text, max_length=100)

# Translation
translator = pipeline("translation", model="Helsinki-NLP/opus-mt-es-en")
result = translator("Hola mundo")
```

---

## Fine-Tuning

```python
from transformers import AutoModelForSequenceClassification, Trainer, TrainingArguments

model = AutoModelForSequenceClassification.from_pretrained("bert-base-uncased", num_labels=2)

training_args = TrainingArguments(
    output_dir="./results",
    num_train_epochs=3,
    per_device_train_batch_size=16,
    learning_rate=2e-5,
    evaluation_strategy="epoch",
)

trainer = Trainer(model=model, args=training_args, train_dataset=train, eval_dataset=test)
trainer.train()
```

---

## Conceptos Relacionados

- [[LLM Fundamentals]] - LLMs
- [[RAG Architecture]] - RAG
- [[ML Model Serving]] - Serving

---

*"Transformers: the architecture that changed AI."*
