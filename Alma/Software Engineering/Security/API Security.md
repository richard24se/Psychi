# API Security 🔒

> Seguridad en APIs: rate limiting, input validation, CORS.

---

## Rate Limiting

```python
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@app.get("/api/data")
@limiter.limit("100/minute")
async def get_data(request: Request):
    return {"data": "..."}
```

---

## Input Validation

```python
from pydantic import BaseModel, validator, Field

class CreateUser(BaseModel):
    name: str = Field(min_length=2, max_length=100)
    email: str = Field(pattern=r'^[\w\.-]+@[\w\.-]+\.\w+$')
    age: int = Field(ge=0, le=150)

    @validator('name')
    def sanitize_name(cls, v):
        return v.strip()
```

---

## CORS Configuration

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://myapp.com"],  # NOT ["*"]
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization"],
    allow_credentials=True,
)
```

---

## Security Headers

| Header | Valor |
|--------|-------|
| `X-Content-Type-Options` | nosniff |
| `X-Frame-Options` | DENY |
| `Strict-Transport-Security` | max-age=31536000 |
| `Content-Security-Policy` | default-src 'self' |

---

## Conceptos Relacionados

- [[OWASP Top 10 Security]] - OWASP
- [[Django Security]] - Django
- [[Flask RESTful APIs]] - Flask APIs
- [[JWT Best Practices]] - JWT

---

*"Every API endpoint is an attack surface."*
