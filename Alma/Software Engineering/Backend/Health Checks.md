# Health Checks 💓

> Endpoints para monitoreo de servicios.

---

## Básico

```python
from fastapi import FastAPI, status
from pydantic import BaseModel


class HealthResponse(BaseModel):
    status: str
    version: str


@app.get("/health", response_model=HealthResponse)
async def health():
    return HealthResponse(
        status="healthy",
        version="1.0.0"
    )


@app.get("/ready")
async def ready():
    """Readiness probe - can handle requests."""
    return {"status": "ready"}


@app.get("/live")
async def live():
    """Liveness probe - is running."""
    return {"status": "alive"}
```

---

## Comprehensive

```python
from datetime import datetime


class DetailedHealth(BaseModel):
    status: str
    timestamp: datetime
    version: str
    dependencies: dict


@app.get("/health/detailed")
async def detailed_health():
    checks = {
        "database": await check_database(),
        "redis": await check_redis(),
        "external_api": await check_api()
    }
    
    all_healthy = all(c["healthy"] for c in checks.values())
    
    return DetailedHealth(
        status="healthy" if all_healthy else "degraded",
        timestamp=datetime.utcnow(),
        version=settings.VERSION,
        dependencies=checks
    )


async def check_database():
    try:
        await db.execute("SELECT 1")
        return {"healthy": True, "latency_ms": 5}
    except Exception as e:
        return {"healthy": False, "error": str(e)}
```

---

## Kubernetes

```yaml
livenessProbe:
  httpGet:
    path: /live
    port: 8000
  initialDelaySeconds: 10
  periodSeconds: 5

readinessProbe:
  httpGet:
    path: /ready
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 10
```

---

## Conceptos Relacionados

- [[Kubernetes Basics]] - K8s
- [[Prometheus Grafana]] - Metrics
- [[OpenTelemetry]] - Observability
- [[Software Engineering]] - Índice

---

*"Know when your service is alive."*
