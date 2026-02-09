# API Versioning 🏷️

> Estrategias para versionar APIs.

---

## Estrategias

```
┌─────────────────────────────────────────────────────────────────┐
│                   API Versioning Strategies                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  URL Path        │  Header          │  Query Param              │
│  ─────────       │  ──────          │  ───────────              │
│  /api/v1/users   │  X-API-Version   │  /users?version=1         │
│  /api/v2/users   │  Accept-Version  │                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## URL Path (Recomendado)

```python
from fastapi import FastAPI, APIRouter


app = FastAPI()

v1_router = APIRouter(prefix="/api/v1")
v2_router = APIRouter(prefix="/api/v2")


@v1_router.get("/users")
async def get_users_v1():
    return {"version": 1, "users": [...]}


@v2_router.get("/users")
async def get_users_v2():
    # Nueva estructura de respuesta
    return {"version": 2, "data": {"users": [...]}}


app.include_router(v1_router)
app.include_router(v2_router)
```

---

## Header Version

```python
from fastapi import Header


@app.get("/users")
async def get_users(x_api_version: str = Header(default="1")):
    if x_api_version == "1":
        return {"users": [...]}
    elif x_api_version == "2":
        return {"data": {"users": [...]}}
```

---

## Deprecation

```python
from fastapi import Depends
import warnings


def deprecated_warning():
    warnings.warn("v1 API is deprecated", DeprecationWarning)


@v1_router.get("/users", deprecated=True)
async def get_users_deprecated(_=Depends(deprecated_warning)):
    return {"users": [...]}
```

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - FastAPI
- [[API Documentation]] - Docs
- [[Semantic Versioning]] - SemVer
- [[Software Engineering]] - Índice

---

*"Never break clients."*
