# API Security Headers 🛡️

> Headers HTTP para seguridad.

---

## Headers Esenciales

```python
from fastapi import FastAPI
from starlette.middleware.base import BaseHTTPMiddleware


class SecurityHeadersMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        response = await call_next(request)
        
        # Prevenir XSS
        response.headers["X-Content-Type-Options"] = "nosniff"
        response.headers["X-XSS-Protection"] = "1; mode=block"
        
        # Prevenir clickjacking
        response.headers["X-Frame-Options"] = "DENY"
        
        # HSTS (solo HTTPS)
        response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
        
        # CSP
        response.headers["Content-Security-Policy"] = "default-src 'self'"
        
        # No referrer
        response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
        
        return response


app.add_middleware(SecurityHeadersMiddleware)
```

---

## Content Security Policy

```python
CSP = "; ".join([
    "default-src 'self'",
    "script-src 'self' 'unsafe-inline'",  # Evitar si posible
    "style-src 'self' 'unsafe-inline'",
    "img-src 'self' data: https:",
    "font-src 'self'",
    "connect-src 'self' api.example.com",
    "frame-ancestors 'none'"
])
```

---

## Rate Limiting Headers

```python
response.headers["X-RateLimit-Limit"] = "100"
response.headers["X-RateLimit-Remaining"] = str(remaining)
response.headers["X-RateLimit-Reset"] = str(reset_time)
```

---

## Conceptos Relacionados

- [[CORS]] - CORS
- [[OWASP Top 10]] - Security
- [[Rate Limiting]] - Throttling
- [[Software Engineering]] - Índice

---

*"Headers are your first line of defense."*
