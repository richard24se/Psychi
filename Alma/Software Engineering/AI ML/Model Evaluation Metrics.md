# Model Evaluation Metrics 📏

> Métricas para evaluar modelos de ML.

---

## Classification

| Métrica | Fórmula | Cuándo |
|---------|---------|--------|
| **Accuracy** | (TP+TN)/(Total) | Balanced classes |
| **Precision** | TP/(TP+FP) | Minimize false positives |
| **Recall** | TP/(TP+FN) | Minimize false negatives |
| **F1** | 2*(P*R)/(P+R) | Balance P and R |
| **AUC-ROC** | Area under curve | General ranking |

```python
from sklearn.metrics import classification_report, roc_auc_score

print(classification_report(y_true, y_pred))
print(f"AUC-ROC: {roc_auc_score(y_true, y_prob):.4f}")
```

---

## Regression

| Métrica | Descripción |
|---------|-------------|
| **MAE** | Mean Absolute Error |
| **MSE** | Mean Squared Error |
| **RMSE** | Root MSE |
| **R²** | Coefficient of determination |
| **MAPE** | Mean Absolute Percentage Error |

---

## Cross-Validation

```python
from sklearn.model_selection import cross_val_score

scores = cross_val_score(model, X, y, cv=5, scoring='f1')
print(f"F1: {scores.mean():.4f} ± {scores.std():.4f}")
```

---

## Conceptos Relacionados

- [[Feature Engineering]] - Features
- [[MLOps Pipeline]] - MLOps
- [[Data Preprocessing for ML]] - Preprocessing

---

*"You can't improve what you don't measure."*
