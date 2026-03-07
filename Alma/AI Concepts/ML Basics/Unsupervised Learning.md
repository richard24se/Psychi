# Unsupervised Learning 🔍

> Aprendizaje no supervisado: descubrir patrones sin etiquetas.

---

## Concepto

```
Input (X) → Modelo → Patrones/Clusters
                       (sin Y)
```

---

## Tipos

| Tipo | Qué Hace | Ejemplo |
|------|----------|---------|
| **Clustering** | Agrupa datos similares | Segmentación de clientes |
| **Dimensionality Reduction** | Reduce features | PCA, t-SNE |
| **Anomaly Detection** | Detecta outliers | Fraude |
| **Association Rules** | Encuentra relaciones | Market basket |

---

## Algoritmos de Clustering

| Algoritmo | Cuándo Usar |
|-----------|-------------|
| K-Means | Clusters esféricos, se sabe K |
| DBSCAN | Clusters irregulares, outliers |
| Hierarchical | Jerarquía de clusters |
| Gaussian Mixture | Clusters probabilísticos |

---

## Ejemplo

```python
from sklearn.cluster import KMeans
from sklearn.decomposition import PCA

# Clustering
kmeans = KMeans(n_clusters=3, random_state=42)
clusters = kmeans.fit_predict(X)

# Reducción de dimensionalidad
pca = PCA(n_components=2)
X_2d = pca.fit_transform(X)
print(f"Varianza explicada: {pca.explained_variance_ratio_.sum():.2f}")
```

---

## Conceptos Relacionados

- [[Supervised Learning]] - Con etiquetas
- [[Anomaly Detection]] - Detección de anomalías
- [[Feature Engineering]] - Features
- [[AI Concepts]] - Índice

---

*"Let the data speak for itself."*
