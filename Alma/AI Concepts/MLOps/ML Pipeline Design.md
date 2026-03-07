# ML Pipeline Design 🔧

> Diseño de pipelines ML: desde datos crudos hasta modelo en producción.

---

## Pipeline Completo

```
┌────────┐    ┌──────────┐    ┌────────────┐    ┌──────────┐
│  Data  │ →  │ Feature  │ →  │  Training  │ →  │Evaluation│
│Ingestion│   │Engineering│   │            │    │          │
└────────┘    └──────────┘    └────────────┘    └────┬─────┘
                                                      │
                                                  Pass? ──→ No → Retrain
                                                      │
                                                     Yes
                                                      │
┌────────────┐    ┌──────────┐    ┌──────────┐       │
│ Monitoring │ ←  │ Serving  │ ←  │  Deploy  │ ←─────┘
└────────────┘    └──────────┘    └──────────┘
```

---

## Herramientas por Etapa

| Etapa | Herramientas |
|-------|-------------|
| **Data** | Airflow, Prefect, dbt |
| **Features** | Feast, Tecton |
| **Training** | MLflow, Weights & Biases |
| **Evaluation** | Evidently, Great Expectations |
| **Deploy** | BentoML, Seldon, TorchServe |
| **Monitoring** | Arize, Whylogs |

---

## MLflow Pipeline

```python
import mlflow

with mlflow.start_run(run_name="pipeline-v2"):
    # 1. Data
    mlflow.log_param("data_version", "2024-01-15")
    
    # 2. Features
    X_train, X_test = prepare_features(df)
    mlflow.log_param("n_features", X_train.shape[1])
    
    # 3. Training
    model = train_model(X_train, y_train)
    mlflow.log_params(model.get_params())
    
    # 4. Evaluation
    metrics = evaluate(model, X_test, y_test)
    mlflow.log_metrics(metrics)
    
    # 5. Register if good
    if metrics["f1"] > 0.90:
        mlflow.sklearn.log_model(model, "model", registered_model_name="my-model")
```

---

## Conceptos Relacionados

- [[Model Versioning]] - Versionado
- [[Feature Stores]] - Feature stores
- [[Model Monitoring]] - Monitoreo
- [[MLOps Pipeline]] - MLOps
- [[AI Concepts]] - Índice

---

*"A good ML pipeline is reproducible, testable, and observable."*
