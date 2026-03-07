# API Versioning Strategies 📦

> Estrategias para versionar APIs de manera segura.

---

## Estrategias

| Estrategia | Ejemplo | Pro | Contra |
|-----------|---------|-----|--------|
| URL Path | /api/v1/users | Simple, claro | URL pollution |
| Query Param | /api/users?version=1 | Flexible | Easy to miss |
| Header | Accept: application/vnd.api.v1+json | Clean URLs | Hidden |
| Content Negotiation | Accept header | RESTful | Complex |

---

## URL Path (más común)

```python
# FastAPI
from fastapi import APIRouter

v1 = APIRouter(prefix="/api/v1")
v2 = APIRouter(prefix="/api/v2")

@v1.get("/users")
async def get_users_v1():
    return {"format": "legacy"}

@v2.get("/users")
async def get_users_v2():
    return {"data": [], "pagination": {}}

app.include_router(v1)
app.include_router(v2)
```

---

## Deprecation

```json
{
  "data": [...],
  "_meta": {
    "api_version": "v1",
    "deprecated": true,
    "sunset": "2025-06-01",
    "migration_guide": "https://docs.example.com/migration/v1-to-v2"
  }
}
```

---

## Conceptos Relacionados

- [[REST API Design Best Practices]] - REST design
- [[GraphQL Fundamentals]] - GraphQL (no versioning)
- [[API Security]] - API security

---

*"Version your API before your first user."*
