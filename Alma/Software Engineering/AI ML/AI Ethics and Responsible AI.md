# AI Ethics and Responsible AI ⚖️

> Ética en IA: bias, fairness, transparency, y governance.

---

## Principios

| Principio | Descripción |
|-----------|-------------|
| **Fairness** | Sin discriminación por race, gender, age |
| **Transparency** | Explicable, auditable |
| **Privacy** | Protección de datos personales |
| **Accountability** | Responsabilidad clara |
| **Safety** | No causar daño |

---

## Bias Detection

```python
from fairlearn.metrics import MetricFrame, demographic_parity_difference

metric_frame = MetricFrame(
    metrics=accuracy_score,
    y_true=y_true,
    y_pred=y_pred,
    sensitive_features=gender,
)

print(metric_frame.by_group)
print(f"Demographic parity: {demographic_parity_difference(y_true, y_pred, sensitive_features=gender)}")
```

---

## Explainability (SHAP)

```python
import shap

explainer = shap.Explainer(model, X_train)
shap_values = explainer(X_test[:100])
shap.plots.beeswarm(shap_values)
```

---

## Conceptos Relacionados

- [[LLM Fundamentals]] - LLMs
- [[MLOps Pipeline]] - MLOps
- [[Compliance and Privacy]] - Compliance

---

*"Build AI that's fair, transparent, and accountable."*
