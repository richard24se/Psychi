# Flask Middleware 🔗

> Before/after request hooks y custom middleware en Flask.

---

## Request Hooks

```python
import time
import logging
import uuid

logger = logging.getLogger(__name__)

@app.before_request
def before_request():
    """Ejecutar antes de cada request."""
    request.start_time = time.monotonic()
    request.request_id = str(uuid.uuid4())
    logger.info("Request %s: %s %s", request.request_id, request.method, request.path)

@app.after_request
def after_request(response):
    """Ejecutar después de cada request."""
    duration = time.monotonic() - request.start_time
    response.headers['X-Request-ID'] = request.request_id
    response.headers['X-Response-Time'] = f"{duration:.3f}s"
    logger.info("Response %s: %d in %.3fs", request.request_id, response.status_code, duration)
    return response

@app.teardown_request
def teardown_request(exception):
    """Limpieza después de cada request (incluso con error)."""
    if exception:
        logger.error("Request failed: %s", exception)
```

---

## WSGI Middleware

```python
class SecurityHeadersMiddleware:
    def __init__(self, app):
        self.app = app
    
    def __call__(self, environ, start_response):
        def custom_start_response(status, headers, exc_info=None):
            headers.append(('X-Content-Type-Options', 'nosniff'))
            headers.append(('X-Frame-Options', 'DENY'))
            return start_response(status, headers, exc_info)
        return self.app(environ, custom_start_response)

# Aplicar
app.wsgi_app = SecurityHeadersMiddleware(app.wsgi_app)
```

---

## Conceptos Relacionados

- [[Flask Application Factory]] - Factory
- [[Flask Authentication]] - Auth hooks
- [[Django Middleware]] - Django middleware
- [[Go Middleware Patterns]] - Go middleware

---

*"Hooks: Flask's lightweight middleware pattern."*
