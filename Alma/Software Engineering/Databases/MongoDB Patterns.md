# MongoDB Patterns 🍃

> Patrones de diseño y modelado en MongoDB.

---

## Modelado

```javascript
// Embedding (1:few, datos leídos juntos)
{
  _id: ObjectId("..."),
  name: "Richard",
  addresses: [
    { type: "home", city: "Lima", country: "PE" },
    { type: "work", city: "New York", country: "US" }
  ]
}

// Referencing (1:many, datos independientes)
// users collection
{ _id: ObjectId("user1"), name: "Richard" }
// orders collection
{ _id: ObjectId("order1"), user_id: ObjectId("user1"), total: 99.99 }
```

---

## Python (PyMongo)

```python
from pymongo import MongoClient

client = MongoClient('mongodb://localhost:27017')
db = client.myapp

# Insert
db.users.insert_one({'name': 'Richard', 'email': 'r@example.com'})

# Find
user = db.users.find_one({'email': 'r@example.com'})
users = db.users.find({'age': {'$gt': 25}}).sort('name', 1).limit(10)

# Aggregation pipeline
pipeline = [
    {'$match': {'status': 'completed'}},
    {'$group': {'_id': '$category', 'total': {'$sum': '$amount'}}},
    {'$sort': {'total': -1}},
]
results = db.orders.aggregate(pipeline)
```

---

## Índices

```python
db.users.create_index('email', unique=True)
db.orders.create_index([('user_id', 1), ('created_at', -1)])
db.products.create_index({'description': 'text'})  # Full-text
```

---

## Embedding vs Referencing

| Criterio | Embedding | Referencing |
|---------|-----------|-------------|
| Relación | 1:few | 1:many, many:many |
| Lectura | Juntos siempre | Independientes |
| Tamaño | < 16MB doc limit | Sin límite |
| Atomicidad | ✅ Sí | ❌ No (multi-doc txn) |

---

## Conceptos Relacionados

- [[PostgreSQL Advanced]] - SQL alternativa
- [[Redis Data Structures]] - Redis
- [[AWS DynamoDB]] - DynamoDB
- [[Flask SQLAlchemy]] - ODM

---

*"MongoDB: document your data naturally."*
