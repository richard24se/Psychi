# Recommender Systems 🎯

> Sistemas de recomendación: collaborative filtering, content-based.

---

## Tipos

| Tipo | Método | Ejemplo |
|------|--------|---------|
| Collaborative | User-item interactions | "Users like you bought..." |
| Content-Based | Item features | "Similar to what you liked..." |
| Hybrid | Ambos | Netflix, Spotify |

---

## Collaborative Filtering

```python
from surprise import SVD, Dataset, Reader, accuracy
from surprise.model_selection import cross_validate

reader = Reader(rating_scale=(1, 5))
data = Dataset.load_from_df(ratings_df[['user_id', 'item_id', 'rating']], reader)

model = SVD(n_factors=100, n_epochs=20, lr_all=0.005, reg_all=0.02)
cross_validate(model, data, measures=['RMSE', 'MAE'], cv=5)
```

---

## Conceptos Relacionados

- [[Feature Engineering]] - Feature eng
- [[Embeddings and Similarity]] - Similarity
- [[ML Model Serving]] - Serving

---

*"The best recommendation is the one you didn't know you needed."*
