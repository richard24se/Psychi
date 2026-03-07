# Supervised Learning 📊

> Aprendizaje supervisado: aprender de datos etiquetados.

---

## Concepto

```
Input (X) → Modelo → Output (Y)
                ↑
         Entrenamiento con
         datos etiquetados
         (X, Y) pairs
```

---

## Tipos

| Tipo | Output | Ejemplo |
|------|--------|---------|
| **Clasificación** | Categoría discreta | Spam/No spam, Fraude/No fraude |
| **Regresión** | Valor continuo | Precio de casa, Temperatura |

---

## Algoritmos

| Algoritmo | Tipo | Cuándo Usar |
|-----------|------|-------------|
| Linear Regression | Regresión | Relación lineal simple |
| Logistic Regression | Clasificación | Clasificación binaria |
| Decision Tree | Ambos | Interpretabilidad |
| Random Forest | Ambos | General purpose |
| SVM | Clasificación | Datos separables |
| XGBoost | Ambos | Competiciones, alta precisión |
| Neural Networks | Ambos | Datos complejos |

---

## Ejemplo

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

# Dividir datos
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

# Entrenar
model = RandomForestClassifier(n_estimators=100)
model.fit(X_train, y_train)

# Evaluar
predictions = model.predict(X_test)
print(f"Accuracy: {accuracy_score(y_test, predictions):.2f}")
```

---

## Conceptos Relacionados

- [[Unsupervised Learning]] - Sin etiquetas
- [[Neural Networks Fundamentals]] - Redes neuronales
- [[Model Evaluation Metrics]] - Métricas
- [[AI Concepts]] - Índice

---

*"Garbage in, garbage out — la calidad de los datos define el modelo."*
