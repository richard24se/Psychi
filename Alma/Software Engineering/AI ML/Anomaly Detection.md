# Anomaly Detection 🔍

> Detección de anomalías con ML.

---

## Algoritmos

| Algoritmo | Tipo | Uso |
|-----------|------|-----|
| Isolation Forest | Unsupervised | General purpose |
| One-Class SVM | Unsupervised | High-dimensional |
| Autoencoder | Deep Learning | Complex patterns |
| Z-Score | Statistical | Simple, univariate |
| DBSCAN | Clustering | Spatial data |

---

## Isolation Forest

```python
from sklearn.ensemble import IsolationForest

model = IsolationForest(contamination=0.05, random_state=42)
model.fit(X_train)

predictions = model.predict(X_test)  # 1=normal, -1=anomaly
anomalies = X_test[predictions == -1]
```

---

## Autoencoder

```python
import torch.nn as nn

class AnomalyAutoencoder(nn.Module):
    def __init__(self, input_dim):
        super().__init__()
        self.encoder = nn.Sequential(
            nn.Linear(input_dim, 64), nn.ReLU(),
            nn.Linear(64, 32), nn.ReLU(),
            nn.Linear(32, 16),
        )
        self.decoder = nn.Sequential(
            nn.Linear(16, 32), nn.ReLU(),
            nn.Linear(32, 64), nn.ReLU(),
            nn.Linear(64, input_dim),
        )
    
    def forward(self, x):
        encoded = self.encoder(x)
        decoded = self.decoder(encoded)
        return decoded
    
# Anomaly = high reconstruction error
```

---

## Conceptos Relacionados

- [[Feature Engineering]] - Features
- [[Model Evaluation Metrics]] - Metrics
- [[Data Quality and Testing]] - Data quality

---

*"Find the needle in the haystack."*
