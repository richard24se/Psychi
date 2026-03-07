# MLOps Pipeline 🔄

> Operaciones de ML: CI/CD para modelos, monitoreo, y retraining.

---

## MLOps Maturity

| Level | Descripción |
|-------|-------------|
| 0 | Manual: notebook → deploy |
| 1 | ML pipeline automated |
| 2 | CI/CD for ML + Auto retrain |
| 3 | Full automation + monitoring |

---

## Pipeline

```
Data → Validate → Feature Eng → Train → Evaluate → Register → Deploy → Monitor
                                                                         ↓
                                                                    Retrain trigger
```

---

## Model Registry (MLflow)

```python
import mlflow

# Register model
model_uri = f"runs:/{run_id}/model"
mlflow.register_model(model_uri, "my-classifier")

# Promote to production
client = mlflow.tracking.MlflowClient()
client.transition_model_version_stage("my-classifier", version=3, stage="Production")
```

---

## Monitoring

| Métrica | Qué Monitorear |
|---------|---------------|
| Data drift | Distribución de features cambia |
| Concept drift | Relación features→target cambia |
| Prediction drift | Distribución de predicciones |
| Latency | Tiempo de inferencia |
| Throughput | Requests por segundo |

---

## Conceptos Relacionados

- [[ML Model Serving]] - Serving
- [[Apache Airflow]] - Orchestration
- [[Data Quality and Testing]] - Data quality

---

*"MLOps: making ML production-ready."*
