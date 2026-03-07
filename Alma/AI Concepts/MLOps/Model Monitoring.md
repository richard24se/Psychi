# Model Monitoring 📊

> Monitoreo de modelos ML en producción: drift, performance, alertas.

---

## Tipos de Drift

| Tipo | Qué Cambia | Ejemplo |
|------|-----------|---------|
| **Data Drift** | Distribución de input | Nuevos patrones de usuarios |
| **Concept Drift** | Relación X→Y | El fraude cambia de táctica |
| **Feature Drift** | Features individuales | Un sensor se descalibra |

---

## Métricas a Monitorear

| Categoría | Métricas |
|-----------|----------|
| **Performance** | Accuracy, F1, latency, throughput |
| **Data Quality** | Missing values, outliers, schema |
| **Drift** | PSI, KL divergence, Wasserstein |
| **Business** | Revenue impact, false positive rate |

---

## Detección de Drift

```python
from scipy.stats import ks_2samp
import numpy as np

def detect_drift(reference: np.array, current: np.array, threshold: float = 0.05) -> dict:
    """Detecta data drift usando Kolmogorov-Smirnov test."""
    statistic, p_value = ks_2samp(reference, current)
    return {
        "drift_detected": p_value < threshold,
        "p_value": p_value,
        "statistic": statistic
    }

# Ejemplo
result = detect_drift(training_data["age"], production_data["age"])
if result["drift_detected"]:
    alert("Data drift detected in 'age' feature!")
```

---

## Herramientas

| Tool | Tipo |
|------|------|
| **Evidently** | Open source, dashboards |
| **Whylogs** | Open source, profiling |
| **Arize** | SaaS, enterprise |
| **Fiddler** | SaaS, explainability |

---

## Conceptos Relacionados

- [[Model Versioning]] - Versionado
- [[A-B Testing for ML]] - A/B testing
- [[ML Pipeline Design]] - Pipelines
- [[AI Concepts]] - Índice

---

*"A model without monitoring is a ticking time bomb."*
