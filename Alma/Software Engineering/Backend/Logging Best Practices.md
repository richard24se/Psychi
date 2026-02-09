# Logging Best Practices 📝

> Logs estructurados para debugging y observabilidad.

---

## Configuración

```python
import logging
import json
from datetime import datetime


class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            "timestamp": datetime.utcnow().isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
            "module": record.module,
            "line": record.lineno
        }
        
        if record.exc_info:
            log_data["exception"] = self.formatException(record.exc_info)
        
        return json.dumps(log_data)


def setup_logging():
    handler = logging.StreamHandler()
    handler.setFormatter(JSONFormatter())
    
    logging.basicConfig(
        level=logging.INFO,
        handlers=[handler]
    )
```

---

## Structured Logging

```python
import structlog


structlog.configure(
    processors=[
        structlog.stdlib.filter_by_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer()
    ],
    wrapper_class=structlog.stdlib.BoundLogger,
    context_class=dict,
    logger_factory=structlog.stdlib.LoggerFactory()
)

logger = structlog.get_logger()

# Uso
logger.info("User created", user_id="123", email="john@example.com")
# {"timestamp": "2024-...", "event": "User created", "user_id": "123", "email": "..."}
```

---

## Context

```python
from contextvars import ContextVar


request_id: ContextVar[str] = ContextVar("request_id")


@app.middleware("http")
async def add_request_id(request, call_next):
    rid = str(uuid.uuid4())
    request_id.set(rid)
    response = await call_next(request)
    response.headers["X-Request-ID"] = rid
    return response


# En logs
logger.info("Processing", request_id=request_id.get())
```

---

## Conceptos Relacionados

- [[OpenTelemetry]] - Observability
- [[Prometheus Grafana]] - Métricas
- [[Error Handling Patterns]] - Errors
- [[Software Engineering]] - Índice

---

*"Good logs save hours of debugging."*
