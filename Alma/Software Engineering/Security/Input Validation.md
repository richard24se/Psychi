# Input Validation 🛡️

> Validar y sanitizar datos de entrada.

---

## Pydantic Models

```python
from pydantic import BaseModel, EmailStr, Field, field_validator
import re


class CreateUserRequest(BaseModel):
    name: str = Field(..., min_length=2, max_length=100)
    email: EmailStr
    age: int = Field(..., ge=0, le=150)
    password: str = Field(..., min_length=8)
    
    @field_validator('name')
    @classmethod
    def sanitize_name(cls, v):
        # Remove special characters
        return re.sub(r'[<>"\']', '', v.strip())
    
    @field_validator('password')
    @classmethod
    def validate_password(cls, v):
        if not re.search(r'[A-Z]', v):
            raise ValueError('Password must have uppercase')
        if not re.search(r'[0-9]', v):
            raise ValueError('Password must have digit')
        return v


@app.post("/users")
async def create_user(request: CreateUserRequest):
    # request ya está validado
    return await user_service.create(request)
```

---

## Path Parameters

```python
from fastapi import Path


@app.get("/users/{user_id}")
async def get_user(
    user_id: str = Path(..., regex=r'^[a-f0-9]{24}$')
):
    return await get_user(user_id)
```

---

## Query Parameters

```python
from fastapi import Query


@app.get("/search")
async def search(
    q: str = Query(..., min_length=3, max_length=100),
    page: int = Query(1, ge=1),
    limit: int = Query(10, ge=1, le=100)
):
    return await search(q, page, limit)
```

---

## Sanitización

```python
import bleach


def sanitize_html(text: str) -> str:
    return bleach.clean(text, tags=[], strip=True)


def sanitize_sql(text: str) -> str:
    # Usar parametrized queries en su lugar
    return text.replace("'", "''")
```

---

## Conceptos Relacionados

- [[Pydantic Deep Dive]] - Pydantic
- [[OWASP Top 10]] - Seguridad
- [[SQL Injection Prevention]] - SQLi
- [[Software Engineering]] - Índice

---

*"Never trust user input."*
