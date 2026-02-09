# Circuit Breaker Pattern 🔌

> Prevenir fallos en cascada en sistemas distribuidos.

---

## Estados

```
┌─────────────────────────────────────────────────────────────────┐
│                     Circuit Breaker States                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│    CLOSED ─────(failures)─────→ OPEN                            │
│       ↑                           │                             │
│       │                      (timeout)                          │
│       │                           ↓                             │
│       └───(success)──── HALF-OPEN                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Implementación

```python
from enum import Enum
from datetime import datetime, timedelta
import logging

logger = logging.getLogger(__name__)


class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"


class CircuitBreaker:
    def __init__(self, failure_threshold: int = 5, reset_timeout: int = 30):
        self.failure_threshold = failure_threshold
        self.reset_timeout = timedelta(seconds=reset_timeout)
        self.failures = 0
        self.state = CircuitState.CLOSED
        self.last_failure_time = None
    
    def can_execute(self) -> bool:
        if self.state == CircuitState.CLOSED:
            return True
        
        if self.state == CircuitState.OPEN:
            if datetime.now() - self.last_failure_time > self.reset_timeout:
                self.state = CircuitState.HALF_OPEN
                return True
            return False
        
        return True  # HALF_OPEN
    
    def record_success(self):
        self.failures = 0
        self.state = CircuitState.CLOSED
    
    def record_failure(self):
        self.failures += 1
        self.last_failure_time = datetime.now()
        
        if self.failures >= self.failure_threshold:
            self.state = CircuitState.OPEN
            logger.warning("Circuit breaker OPEN")


# Uso
breaker = CircuitBreaker()

async def call_external_service():
    if not breaker.can_execute():
        raise Exception("Circuit is OPEN")
    
    try:
        result = await external_api.call()
        breaker.record_success()
        return result
    except Exception as e:
        breaker.record_failure()
        raise
```

---

## Conceptos Relacionados

- [[Retry Pattern]] - Reintentos
- [[Bulkhead Pattern]] - Aislamiento
- [[Microservices Patterns]] - Patrones
- [[Software Engineering]] - Índice

---

*"Fail fast, recover faster."*
