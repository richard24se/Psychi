# Feature Stores 🏪

> Feature stores: repositorio centralizado de features para ML.

---

## Concepto

```
Raw Data → Feature Engineering → Feature Store → Model Training
                                      ↓
                                 Model Serving (online)
```

---

## Problema que Resuelve

| Sin Feature Store | Con Feature Store |
|-------------------|-------------------|
| Features duplicadas | Repositorio central |
| Training/Serving skew | Mismas features |
| Sin reutilización | Compartir entre equipos |
| Sin versionado | Versionado automático |

---

## Herramientas

| Tool | Tipo | Característica |
|------|------|---------------|
| **Feast** | Open source | Python-native, flexible |
| **Tecton** | Managed | Enterprise, real-time |
| **Vertex AI FS** | GCP | Integrado con Vertex |
| **SageMaker FS** | AWS | Integrado con SageMaker |
| **Databricks FS** | Cloud | Unity Catalog |

---

## Feast Ejemplo

```python
from feast import FeatureStore

store = FeatureStore(repo_path="feature_repo/")

# Obtener features para training
training_df = store.get_historical_features(
    entity_df=entity_df,
    features=[
        "user_features:age",
        "user_features:total_purchases",
        "user_features:avg_order_value"
    ]
).to_df()

# Obtener features online (serving)
online_features = store.get_online_features(
    features=["user_features:age", "user_features:total_purchases"],
    entity_rows=[{"user_id": 123}]
).to_dict()
```

---

## Conceptos Relacionados

- [[Feature Engineering]] - Feature engineering
- [[ML Pipeline Design]] - Pipelines
- [[Model Versioning]] - Versionado
- [[AI Concepts]] - Índice

---

*"Feature store: single source of truth for ML features."*
