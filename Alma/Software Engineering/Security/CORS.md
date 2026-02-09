# CORS 🌐

> Cross-Origin Resource Sharing para APIs.

---

## Problema

```javascript
// Frontend en localhost:3000
fetch('http://api.example.com/data')
// ❌ CORS error: No 'Access-Control-Allow-Origin' header
```

---

## FastAPI CORS

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware


app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:3000",
        "https://myapp.com"
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## Configuración Producción

```python
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    cors_origins: list = ["https://myapp.com"]
    cors_allow_credentials: bool = True


settings = Settings()

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    allow_credentials=settings.cors_allow_credentials,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
    expose_headers=["X-Request-ID"],
    max_age=600  # Preflight cache
)
```

---

## Headers

```
Preflight Request (OPTIONS):
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Content-Type

Response:
Access-Control-Allow-Origin: https://myapp.com
Access-Control-Allow-Methods: POST
Access-Control-Allow-Headers: Content-Type
Access-Control-Max-Age: 600
```

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - FastAPI
- [[OWASP Top 10]] - Seguridad
- [[API Security]] - Seguridad API
- [[Software Engineering]] - Índice

---

*"Allow the right origins only."*
