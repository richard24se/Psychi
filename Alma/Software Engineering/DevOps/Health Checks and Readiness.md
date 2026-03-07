# Health Checks and Readiness ❤️

> Health checks para servicios: liveness, readiness, startup.

---

## Tipos

| Check | Pregunta | Falla → |
|-------|---------|---------|
| **Liveness** | ¿Está vivo? | Restart container |
| **Readiness** | ¿Puede recibir tráfico? | Remove from LB |
| **Startup** | ¿Ya inició? | Wait |

---

## FastAPI

```python
from fastapi import FastAPI

@app.get("/health/live")
async def liveness():
    return {"status": "alive"}

@app.get("/health/ready")
async def readiness():
    checks = {
        "database": await check_db(),
        "redis": await check_redis(),
        "disk": check_disk_space(),
    }
    all_ok = all(checks.values())
    return JSONResponse(
        status_code=200 if all_ok else 503,
        content={"status": "ready" if all_ok else "not_ready", "checks": checks}
    )
```

---

## Kubernetes

```yaml
spec:
  containers:
  - name: app
    livenessProbe:
      httpGet:
        path: /health/live
        port: 8000
      initialDelaySeconds: 5
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /health/ready
        port: 8000
      periodSeconds: 5
```

---

## Conceptos Relacionados

- [[Kubernetes Deployments]] - K8s
- [[Prometheus and Grafana]] - Monitoring
- [[12 Factor App]] - Factor IX

---

*"Know when your service is ready to serve."*
