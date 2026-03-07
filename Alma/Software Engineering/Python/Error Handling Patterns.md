# Error Handling Patterns 🚨

> Patrones de manejo de errores en aplicaciones.

---

## Python

```python
import logging

logger = logging.getLogger(__name__)

class AppError(Exception):
    def __init__(self, message: str, code: str, status: int = 500):
        self.message = message
        self.code = code
        self.status = status

class NotFoundError(AppError):
    def __init__(self, resource: str, id: str):
        super().__init__(f"{resource} {id} not found", "NOT_FOUND", 404)

class ValidationError(AppError):
    def __init__(self, details: dict):
        super().__init__("Validation failed", "VALIDATION_ERROR", 422)
        self.details = details

# FastAPI error handler
@app.exception_handler(AppError)
async def app_error_handler(request, exc):
    logger.error(f"AppError: {exc.code} - {exc.message}")
    return JSONResponse(
        status_code=exc.status,
        content={"error": {"code": exc.code, "message": exc.message}},
    )
```

---

## Patterns

| Pattern | Descripción |
|---------|-------------|
| Error hierarchy | Base → specific exceptions |
| Result type | Return (value, error) |
| Retry with backoff | Transient failures |
| Circuit breaker | Stop cascading failures |
| Dead letter queue | Failed messages |
| Graceful degradation | Fallback behavior |

---

## Conceptos Relacionados

- [[Python Logging Best Practices]] - Logging
- [[FastAPI Deep Dive]] - FastAPI
- [[Incident Response]] - Incident mgmt

---

*"Handle errors gracefully, fail loudly."*
