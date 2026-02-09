# Prometheus Metrics 📈

> Métricas y monitoreo con Prometheus.

---

## Setup FastAPI

```python
from prometheus_client import Counter, Histogram, generate_latest
from fastapi import FastAPI, Response


# Métricas
REQUEST_COUNT = Counter(
    "http_requests_total",
    "Total HTTP requests",
    ["method", "endpoint", "status"]
)

REQUEST_LATENCY = Histogram(
    "http_request_duration_seconds",
    "Request latency",
    ["method", "endpoint"]
)


# Middleware
@app.middleware("http")
async def metrics_middleware(request, call_next):
    start = time.time()
    response = await call_next(request)
    
    REQUEST_COUNT.labels(
        method=request.method,
        endpoint=request.url.path,
        status=response.status_code
    ).inc()
    
    REQUEST_LATENCY.labels(
        method=request.method,
        endpoint=request.url.path
    ).observe(time.time() - start)
    
    return response


# Endpoint de métricas
@app.get("/metrics")
def metrics():
    return Response(generate_latest(), media_type="text/plain")
```

---

## Tipos de Métricas

```python
from prometheus_client import Counter, Gauge, Histogram, Summary


# Counter: solo incrementa
errors = Counter("errors_total", "Total errors")
errors.inc()

# Gauge: sube y baja
active_connections = Gauge("active_connections", "Active connections")
active_connections.set(42)

# Histogram: distribución de valores
latency = Histogram("latency_seconds", "Latency", buckets=[0.1, 0.5, 1.0])
latency.observe(0.3)
```

---

## Prometheus Config

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'myapp'
    static_configs:
      - targets: ['app:8000']
```

---

## Conceptos Relacionados

- [[OpenTelemetry Basics]] - Tracing
- [[Health Checks]] - Health
- [[Docker Containerization]] - Deploy
- [[Software Engineering]] - Índice

---

*"If you can't measure it, you can't improve it."*
