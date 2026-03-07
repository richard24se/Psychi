# A-B Testing for ML 🧪

> Experimentación controlada para comparar modelos ML en producción.

---

## Concepto

```
Users ──→ Split (50/50) ──→ Model A (control)
                          ──→ Model B (treatment)
                                    ↓
                            Compare metrics
                                    ↓
                          Statistical significance?
                            Yes → Deploy winner
                            No  → Continue test
```

---

## Diseño

| Componente | Descripción |
|------------|-------------|
| **Hipótesis** | "Model B mejora conversión en 5%" |
| **Métrica primaria** | CTR, conversión, revenue |
| **Tamaño de muestra** | Cálculo de power analysis |
| **Duración** | Suficiente para significancia |
| **Segmentación** | Random, por user_id hash |

---

## Implementación

```python
import hashlib
from scipy import stats

def assign_variant(user_id: str, experiment: str) -> str:
    """Asigna variante de forma determinista."""
    hash_input = f"{user_id}:{experiment}"
    hash_value = int(hashlib.md5(hash_input.encode()).hexdigest(), 16)
    return "control" if hash_value % 100 < 50 else "treatment"

def analyze_experiment(control_conversions, control_total,
                       treatment_conversions, treatment_total):
    """Analiza significancia estadística."""
    p_control = control_conversions / control_total
    p_treatment = treatment_conversions / treatment_total
    
    z_stat, p_value = stats.proportions_ztest(
        [control_conversions, treatment_conversions],
        [control_total, treatment_total]
    )
    
    return {
        "control_rate": p_control,
        "treatment_rate": p_treatment,
        "lift": (p_treatment - p_control) / p_control * 100,
        "p_value": p_value,
        "significant": p_value < 0.05
    }
```

---

## Conceptos Relacionados

- [[Model Monitoring]] - Monitoreo
- [[Feature Flags]] - Feature flags
- [[Model Versioning]] - Versionado
- [[AI Concepts]] - Índice

---

*"Don't guess, test."*
