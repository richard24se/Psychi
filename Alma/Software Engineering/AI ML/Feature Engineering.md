# Feature Engineering 🔧

> Ingeniería de features para modelos de ML.

---

## Técnicas

| Técnica | Uso |
|---------|-----|
| One-Hot Encoding | Categorías nominales |
| Label Encoding | Categorías ordinales |
| Binning | Discretizar continuas |
| Log Transform | Skewed distributions |
| Polynomial | Relaciones no lineales |
| Interaction | Feature combinations |

---

## Scikit-Learn Pipelines

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestClassifier

numeric_features = ['age', 'salary', 'experience']
categorical_features = ['department', 'role']

preprocessor = ColumnTransformer([
    ('num', StandardScaler(), numeric_features),
    ('cat', OneHotEncoder(handle_unknown='ignore'), categorical_features),
])

pipeline = Pipeline([
    ('preprocessor', preprocessor),
    ('classifier', RandomForestClassifier(n_estimators=100)),
])

pipeline.fit(X_train, y_train)
score = pipeline.score(X_test, y_test)
```

---

## Feature Store

| Tool | Tipo |
|------|------|
| Feast | Open source |
| Tecton | Managed |
| Vertex AI Feature Store | GCP |
| SageMaker Feature Store | AWS |

---

## Conceptos Relacionados

- [[MLOps Pipeline]] - MLOps
- [[Data Quality and Testing]] - Data quality
- [[Apache Spark Fundamentals]] - Feature eng at scale

---

*"Good features > complex models."*
