# ML Model Serving 🚀

> Desplegar modelos de ML en producción.

---

## FastAPI + Model

```python
from fastapi import FastAPI
import joblib
import numpy as np

app = FastAPI()
model = joblib.load("model.pkl")

@app.post("/predict")
async def predict(features: list[float]):
    prediction = model.predict(np.array([features]))
    return {"prediction": prediction[0].tolist()}
```

---

## Opciones de Serving

| Herramienta | Tipo | Uso |
|------------|------|-----|
| FastAPI | API wrapper | Simple models |
| TorchServe | PyTorch native | Deep learning |
| TF Serving | TensorFlow | TF models |
| Triton | Multi-framework | GPU inference |
| BentoML | ML-specific | Any framework |
| MLflow | Full lifecycle | Experiment + serve |

---

## MLflow

```python
import mlflow

with mlflow.start_run():
    mlflow.log_param("learning_rate", 0.01)
    mlflow.log_metric("accuracy", 0.95)
    mlflow.sklearn.log_model(model, "model")

# Serve
# mlflow models serve -m runs:/<run_id>/model -p 5000
```

---

## Conceptos Relacionados

- [[LLM Fundamentals]] - LLMs
- [[RAG Architecture]] - RAG
- [[Docker Multi-Stage Builds]] - Docker
- [[Kubernetes Deployments]] - K8s

---

*"A model is only valuable when it's in production."*
