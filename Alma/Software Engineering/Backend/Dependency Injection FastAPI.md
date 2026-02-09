# Dependency Injection FastAPI 💉

> Inyección de dependencias para código limpio.

---

## Concepto

```
┌─────────────────────────────────────────────────────────────────┐
│               Dependency Injection Benefits                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ✓ Testabilidad   - Mock dependencies fácilmente               │
│  ✓ Reutilización  - Una vez, usar en múltiples endpoints        │
│  ✓ Separación     - Business logic vs infrastructure           │
│  ✓ Configuración  - Cambiar implementación sin tocar código    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Básico

```python
from fastapi import FastAPI, Depends


def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()


@app.get("/users")
async def get_users(db = Depends(get_db)):
    return db.query(User).all()
```

---

## Class Dependencies

```python
class UserService:
    def __init__(self, db = Depends(get_db)):
        self.db = db
    
    def get_user(self, id: str):
        return self.db.query(User).filter(User.id == id).first()


@app.get("/users/{id}")
async def get_user(id: str, service: UserService = Depends()):
    return service.get_user(id)
```

---

## Dependency Chain

```python
def get_current_user(token: str = Depends(oauth2_scheme)):
    return decode_token(token)


def get_current_admin(user = Depends(get_current_user)):
    if not user.is_admin:
        raise HTTPException(403, "Not admin")
    return user


@app.delete("/users/{id}")
async def delete_user(id: str, admin = Depends(get_current_admin)):
    # Solo admins
    pass
```

---

## Testing

```python
def override_get_db():
    return MockDatabase()


app.dependency_overrides[get_db] = override_get_db
```

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - FastAPI
- [[Repository Pattern]] - Pattern
- [[Clean Architecture]] - Architecture
- [[Software Engineering]] - Índice

---

*"Inject, don't construct."*
