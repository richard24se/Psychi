# Django Middleware 🔗

> Hooks que procesan requests/responses globalmente.

---

## Cómo Funciona

```
Request → Middleware 1 → Middleware 2 → View → Middleware 2 → Middleware 1 → Response
```

---

## Custom Middleware

```python
import time
import logging

logger = logging.getLogger(__name__)

class RequestTimingMiddleware:
    """Mide el tiempo de cada request."""
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        start = time.monotonic()
        response = self.get_response(request)
        duration = time.monotonic() - start
        
        logger.info(
            "%s %s %d %.3fs",
            request.method, request.path,
            response.status_code, duration,
        )
        response['X-Response-Time'] = f"{duration:.3f}s"
        return response


class SecurityHeadersMiddleware:
    """Agrega headers de seguridad."""
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        response = self.get_response(request)
        response['X-Content-Type-Options'] = 'nosniff'
        response['X-Frame-Options'] = 'DENY'
        response['Strict-Transport-Security'] = 'max-age=31536000'
        return response
```

---

## Registrar

```python
# settings.py
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'myapp.middleware.RequestTimingMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'myapp.middleware.SecurityHeadersMiddleware',
]
```

---

## Hooks Especiales

```python
class AdvancedMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        response = self.get_response(request)
        return response
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """Antes de ejecutar la view."""
        pass
    
    def process_exception(self, request, exception):
        """Si la view lanza excepción."""
        logger.error("Exception: %s", exception)
        return None  # None = propagar, Response = responder
    
    def process_template_response(self, request, response):
        """Antes de renderizar template."""
        return response
```

---

## Conceptos Relacionados

- [[Django Security]] - Seguridad
- [[Django REST Framework]] - DRF middleware
- [[Go Middleware Patterns]] - Middleware en Go
- [[FastAPI Advanced Patterns]] - Middleware FastAPI

---

*"Middleware: el punto donde vive la cross-cutting logic."*
