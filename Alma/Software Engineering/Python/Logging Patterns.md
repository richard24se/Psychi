# Logging Patterns 📝

> Patrones avanzados de logging.

---

## Structured Logging

```python
import structlog


# Configuración
structlog.configure(
    processors=[
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer()
    ]
)

logger = structlog.get_logger()

# Uso
logger.info("user_created", user_id="123", email="john@example.com")

# Output: {"event": "user_created", "user_id": "123", "email": "john@example.com", "timestamp": "..."}
```

---

## Contextual Logging

```python
from contextvars import ContextVar


request_id_var: ContextVar[str] = ContextVar("request_id")


class RequestContextProcessor:
    def __call__(self, logger, method_name, event_dict):
        request_id = request_id_var.get(None)
        if request_id:
            event_dict["request_id"] = request_id
        return event_dict


# Middleware
@app.middleware("http")
async def add_request_context(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID", str(uuid.uuid4()))
    request_id_var.set(request_id)
    return await call_next(request)
```

---

## Log Levels

```python
import logging


# Levels (ascending)
logging.DEBUG      # Detailed debug info
logging.INFO       # General information
logging.WARNING    # Something unexpected
logging.ERROR      # Error, operation failed
logging.CRITICAL   # Critical, system unstable
```

---

## Best Practices

- Log at the right level
- Include context (user_id, request_id)
- Use structured format (JSON)
- Don't log sensitive data

---

## Conceptos Relacionados

- [[Logging Best Practices]] - Basics
- [[OpenTelemetry]] - Observability
- [[Error Handling Patterns]] - Errors
- [[Software Engineering]] - Índice

---

*"Good logs tell a story."*
