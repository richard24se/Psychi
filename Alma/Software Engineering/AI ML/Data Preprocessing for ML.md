# Data Preprocessing for ML 🧹

> Limpieza y preparación de datos para modelos de ML.

---

## Pipeline

```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.impute import SimpleImputer

# Load
df = pd.read_csv('data.csv')

# Missing values
imputer_num = SimpleImputer(strategy='median')
imputer_cat = SimpleImputer(strategy='most_frequent')

# Outlier detection
Q1 = df['salary'].quantile(0.25)
Q3 = df['salary'].quantile(0.75)
IQR = Q3 - Q1
df_clean = df[(df['salary'] >= Q1 - 1.5*IQR) & (df['salary'] <= Q3 + 1.5*IQR)]

# Split BEFORE any transformation
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
```

---

## Common Mistakes

| ❌ Error | ✅ Correcto |
|---------|-----------|
| Scale before split | Scale after split |
| Drop all nulls | Impute or flag |
| Ignore class imbalance | SMOTE or weights |
| Forget feature scaling | StandardScaler |

---

## Conceptos Relacionados

- [[Feature Engineering]] - Features
- [[Data Quality and Testing]] - Data quality
- [[Python ETL Patterns]] - ETL

---

*"Garbage in, garbage out. Clean your data."*
