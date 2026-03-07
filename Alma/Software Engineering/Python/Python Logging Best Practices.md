# Python Logging Best Practices 📋

> Logging estructurado y configuración avanzada.

---

## Structured Logging

```python
import logging
import json

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            "timestamp": self.formatTime(record),
            "level": record.levelname,
            "message": record.getMessage(),
            "module": record.module,
            "function": record.funcName,
        }
        if record.exc_info:
            log_data["exception"] = self.formatException(record.exc_info)
        return json.dumps(log_data)

handler = logging.StreamHandler()
handler.setFormatter(JSONFormatter())
logger = logging.getLogger(__name__)
logger.addHandler(handler)
```

---

## Structlog

```python
import structlog

structlog.configure(
    processors=[
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.add_log_level,
        structlog.processors.JSONRenderer(),
    ]
)

logger = structlog.get_logger()
logger.info("user.login", user_id=123, ip="192.168.1.1")
```

---

## Log Levels

| Level | Cuándo |
|-------|--------|
| DEBUG | Development details |
| INFO | Normal operations |
| WARNING | Unexpected but handled |
| ERROR | Error that needs attention |
| CRITICAL | System failure |

---

## Conceptos Relacionados

- [[ELK Stack]] - Log aggregation
- [[Prometheus and Grafana]] - Monitoring
- [[Cloud Monitoring and Alerting]] - Alerting

---

*"Structured logs: search, filter, alert."*
