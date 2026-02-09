# Microservices Patterns 🏗️

> Patrones para diseñar sistemas distribuidos robustos.

---

## Contenido

1. [Arquitectura](#arquitectura)
2. [Comunicación](#comunicación)
3. [Resiliencia](#resiliencia)
4. [Observabilidad](#observabilidad)

---

## Arquitectura

### API Gateway

```python
# gateway.py
"""API Gateway con FastAPI."""
from fastapi import FastAPI, Request
import httpx
import logging

logger = logging.getLogger(__name__)

app = FastAPI()

SERVICES = {
    "users": "http://users-service:8001",
    "orders": "http://orders-service:8002",
    "products": "http://products-service:8003"
}


@app.api_route("/{service}/{path:path}", methods=["GET", "POST", "PUT", "DELETE"])
async def gateway(service: str, path: str, request: Request):
    """Proxy a microservicios."""
    if service not in SERVICES:
        return {"error": "Service not found"}
    
    async with httpx.AsyncClient() as client:
        url = f"{SERVICES[service]}/{path}"
        
        response = await client.request(
            method=request.method,
            url=url,
            headers=dict(request.headers),
            content=await request.body()
        )
        
        return response.json()
```

### Service Discovery

```python
# discovery.py
"""Service discovery pattern."""
import consul


class ServiceRegistry:
    """Registry con Consul."""
    
    def __init__(self):
        self.consul = consul.Consul()
    
    def register(self, name: str, host: str, port: int):
        """Registra servicio."""
        self.consul.agent.service.register(
            name=name,
            service_id=f"{name}-{port}",
            address=host,
            port=port,
            check=consul.Check.http(f"http://{host}:{port}/health", interval="10s")
        )
    
    def discover(self, name: str) -> list:
        """Descubre instancias de servicio."""
        _, services = self.consul.health.service(name, passing=True)
        return [
            f"{s['Service']['Address']}:{s['Service']['Port']}"
            for s in services
        ]
```

---

## Comunicación

### Sync (REST/gRPC)

```python
# sync_comm.py
"""Comunicación síncrona."""
import httpx
from functools import lru_cache


class UserClient:
    """Cliente para user-service."""
    
    def __init__(self, base_url: str):
        self.base_url = base_url
    
    async def get_user(self, user_id: int) -> dict:
        async with httpx.AsyncClient() as client:
            response = await client.get(f"{self.base_url}/users/{user_id}")
            return response.json()
```

### Async (Message Queue)

```python
# async_comm.py
"""Comunicación asíncrona con RabbitMQ."""
import aio_pika
import json


class MessagePublisher:
    """Publicador de mensajes."""
    
    async def publish(self, queue: str, message: dict):
        connection = await aio_pika.connect_robust("amqp://localhost")
        
        async with connection:
            channel = await connection.channel()
            await channel.default_exchange.publish(
                aio_pika.Message(body=json.dumps(message).encode()),
                routing_key=queue
            )


class MessageConsumer:
    """Consumidor de mensajes."""
    
    async def consume(self, queue: str, callback):
        connection = await aio_pika.connect_robust("amqp://localhost")
        channel = await connection.channel()
        
        queue = await channel.declare_queue(queue)
        
        async with queue.iterator() as queue_iter:
            async for message in queue_iter:
                async with message.process():
                    data = json.loads(message.body)
                    await callback(data)
```

---

## Resiliencia

### Circuit Breaker

```python
# circuit_breaker.py
"""Circuit breaker pattern."""
import asyncio
from enum import Enum
from datetime import datetime, timedelta


class State(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"


class CircuitBreaker:
    """Circuit breaker para servicios externos."""
    
    def __init__(self, failure_threshold: int = 5, recovery_timeout: int = 30):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.failures = 0
        self.state = State.CLOSED
        self.last_failure = None
    
    async def call(self, func, *args, **kwargs):
        if self.state == State.OPEN:
            if datetime.now() - self.last_failure > timedelta(seconds=self.recovery_timeout):
                self.state = State.HALF_OPEN
            else:
                raise Exception("Circuit is OPEN")
        
        try:
            result = await func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise
    
    def _on_success(self):
        self.failures = 0
        self.state = State.CLOSED
    
    def _on_failure(self):
        self.failures += 1
        self.last_failure = datetime.now()
        if self.failures >= self.failure_threshold:
            self.state = State.OPEN


# Uso
breaker = CircuitBreaker()
result = await breaker.call(external_api_call)
```

### Retry con Backoff

```python
# retry.py
"""Retry con exponential backoff."""
import asyncio
from functools import wraps


def retry_with_backoff(max_retries: int = 3, base_delay: float = 1.0):
    """Decorator para retry con backoff exponencial."""
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            for attempt in range(max_retries):
                try:
                    return await func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_retries - 1:
                        raise
                    delay = base_delay * (2 ** attempt)
                    await asyncio.sleep(delay)
        return wrapper
    return decorator


@retry_with_backoff(max_retries=3)
async def call_external_service():
    # ... llamada que puede fallar
    pass
```

---

## Observabilidad

### Logging Estructurado

```python
# structured_logging.py
"""Logging estructurado con correlación."""
import logging
import json
import uuid
from contextvars import ContextVar

request_id: ContextVar[str] = ContextVar("request_id", default="")


class JSONFormatter(logging.Formatter):
    def format(self, record):
        return json.dumps({
            "timestamp": self.formatTime(record),
            "level": record.levelname,
            "message": record.getMessage(),
            "request_id": request_id.get(),
            "service": "my-service"
        })
```

### Health Checks

```python
# health.py
"""Health checks para Kubernetes."""
from fastapi import FastAPI

app = FastAPI()


@app.get("/health/live")
async def liveness():
    """Liveness probe."""
    return {"status": "alive"}


@app.get("/health/ready")
async def readiness():
    """Readiness probe - verifica dependencias."""
    checks = {
        "database": await check_database(),
        "redis": await check_redis()
    }
    
    if all(checks.values()):
        return {"status": "ready", "checks": checks}
    return {"status": "not ready", "checks": checks}
```

---

## Conceptos Relacionados

- [[Clean Architecture]] - Arquitectura limpia
- [[AsyncIO Deep Dive]] - Comunicación async
- [[Redis Caching]] - Caching distribuido
- [[FastAPI Zero to Hero]] - APIs con FastAPI
- [[Software Engineering]] - Índice principal

---

*"Microservices: small services that work together."*
