# MongoDB Python 🍃

> Base de datos NoSQL orientada a documentos.

---

## Instalación

```bash
pip install motor  # Async
pip install pymongo  # Sync
```

---

## Async con Motor

```python
# mongo_client.py
"""Cliente MongoDB async con Motor."""
from motor.motor_asyncio import AsyncIOMotorClient
from typing import Optional, List
import os
import logging

logger = logging.getLogger(__name__)

MONGO_URL = os.getenv("MONGODB_URL", "mongodb://localhost:27017")


class MongoClient:
    """Cliente singleton para MongoDB."""
    
    _client: Optional[AsyncIOMotorClient] = None
    
    @classmethod
    def get_client(cls) -> AsyncIOMotorClient:
        if cls._client is None:
            cls._client = AsyncIOMotorClient(MONGO_URL)
        return cls._client
    
    @classmethod
    def get_database(cls, name: str = "app"):
        return cls.get_client()[name]
    
    @classmethod
    async def close(cls):
        if cls._client:
            cls._client.close()
            cls._client = None


# Obtener colección
db = MongoClient.get_database()
users_collection = db.users
```

---

## CRUD Operations

```python
# crud.py
"""Operaciones CRUD con MongoDB."""
from bson import ObjectId
from datetime import datetime


async def create_user(email: str, name: str) -> str:
    """Crea usuario y retorna ID."""
    user = {
        "email": email,
        "name": name,
        "created_at": datetime.utcnow(),
        "active": True
    }
    
    result = await users_collection.insert_one(user)
    logger.info(f"Created user {result.inserted_id}")
    return str(result.inserted_id)


async def get_user(user_id: str) -> Optional[dict]:
    """Obtiene usuario por ID."""
    user = await users_collection.find_one(
        {"_id": ObjectId(user_id)}
    )
    if user:
        user["id"] = str(user.pop("_id"))
    return user


async def update_user(user_id: str, **updates) -> bool:
    """Actualiza usuario."""
    result = await users_collection.update_one(
        {"_id": ObjectId(user_id)},
        {"$set": updates}
    )
    return result.modified_count > 0


async def delete_user(user_id: str) -> bool:
    """Elimina usuario."""
    result = await users_collection.delete_one(
        {"_id": ObjectId(user_id)}
    )
    return result.deleted_count > 0


async def find_users(
    filter: dict = {},
    skip: int = 0,
    limit: int = 100
) -> List[dict]:
    """Busca usuarios con filtro."""
    cursor = users_collection.find(filter).skip(skip).limit(limit)
    
    users = []
    async for user in cursor:
        user["id"] = str(user.pop("_id"))
        users.append(user)
    
    return users
```

---

## Aggregations

```python
# aggregations.py
"""Aggregation pipelines."""

async def get_user_stats():
    """Estadísticas de usuarios."""
    pipeline = [
        {"$match": {"active": True}},
        {"$group": {
            "_id": "$role",
            "count": {"$sum": 1},
            "avg_age": {"$avg": "$age"}
        }},
        {"$sort": {"count": -1}}
    ]
    
    cursor = users_collection.aggregate(pipeline)
    return await cursor.to_list(length=100)


async def search_users(query: str):
    """Búsqueda de texto."""
    # Requiere índice de texto: db.users.createIndex({name: "text"})
    pipeline = [
        {"$match": {"$text": {"$search": query}}},
        {"$project": {
            "name": 1,
            "email": 1,
            "score": {"$meta": "textScore"}
        }},
        {"$sort": {"score": -1}},
        {"$limit": 10}
    ]
    
    cursor = users_collection.aggregate(pipeline)
    return await cursor.to_list(length=10)
```

---

## Índices

```python
# indexes.py
"""Crear índices."""

async def create_indexes():
    """Crea índices necesarios."""
    await users_collection.create_index("email", unique=True)
    await users_collection.create_index([("name", "text")])
    await users_collection.create_index(
        "created_at", 
        expireAfterSeconds=86400 * 30  # TTL 30 días
    )
```

---

## Conceptos Relacionados

- [[SQLAlchemy Async]] - ORM relacional
- [[Redis Caching]] - Caching
- [[FastAPI Zero to Hero]] - API integration
- [[Software Engineering]] - Índice principal

---

*"NoSQL at scale with MongoDB."*
