# Model Versioning 📦

> Versionado de modelos ML: tracking, registro, reproducibilidad.

---

## MLflow Model Registry

```python
import mlflow

# Log experiment
with mlflow.start_run():
    mlflow.log_params({"lr": 0.01, "epochs": 100, "batch_size": 32})
    mlflow.log_metrics({"accuracy": 0.95, "f1": 0.93, "loss": 0.12})
    mlflow.sklearn.log_model(model, "model")

# Register model
mlflow.register_model(
    "runs:/abc123/model",
    "fraud-detector"
)

# Transition stages
client = mlflow.MlflowClient()
client.transition_model_version_stage(
    name="fraud-detector",
    version=3,
    stage="Production"
)
```

---

## Stages

```
None → Staging → Production → Archived
```

| Stage | Uso |
|-------|-----|
| **None** | Recién registrado |
| **Staging** | Testing, validation |
| **Production** | Serving en prod |
| **Archived** | Retirado |

---

## Conceptos Relacionados

- [[ML Pipeline Design]] - Pipelines
- [[Model Monitoring]] - Monitoreo
- [[MLOps Pipeline]] - MLOps
- [[AI Concepts]] - Índice

---

*"Version your models like you version your code."*
