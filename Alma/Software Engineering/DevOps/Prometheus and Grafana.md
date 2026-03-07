# Prometheus and Grafana 📊

> Monitoring stack: métricas con Prometheus, visualización con Grafana.

---

## Prometheus

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'myapp'
    static_configs:
      - targets: ['web:8000']
  
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']
  
  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']
```

---

## Métricas en Python (FastAPI)

```python
from prometheus_client import Counter, Histogram, generate_latest
from starlette.middleware.base import BaseHTTPMiddleware

REQUEST_COUNT = Counter('http_requests_total', 'Total requests', ['method', 'endpoint', 'status'])
REQUEST_LATENCY = Histogram('http_request_duration_seconds', 'Request latency', ['method', 'endpoint'])

class MetricsMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        with REQUEST_LATENCY.labels(request.method, request.url.path).time():
            response = await call_next(request)
            REQUEST_COUNT.labels(request.method, request.url.path, response.status_code).inc()
        return response

@app.get('/metrics')
async def metrics():
    return Response(generate_latest(), media_type='text/plain')
```

---

## PromQL (Queries)

```promql
# Request rate por segundo
rate(http_requests_total[5m])

# Latencia P99
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# Error rate
sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))

# Alertas
ALERT HighErrorRate
  IF sum(rate(http_requests_total{status="500"}[5m])) > 0.1
  FOR 5m
  LABELS { severity = "critical" }
```

---

## Grafana Dashboard

| Panel | Query |
|-------|-------|
| Request Rate | `rate(http_requests_total[5m])` |
| P99 Latency | `histogram_quantile(0.99, ...)` |
| Error Rate | `sum(rate({status=~"5.."})) / sum(rate(total))` |
| CPU Usage | `rate(process_cpu_seconds_total[5m])` |
| Memory | `process_resident_memory_bytes` |

---

## Conceptos Relacionados

- [[ELK Stack]] - Logging
- [[Kubernetes Deployments]] - K8s monitoring
- [[Non-Blocking IO Architecture]] - Performance

---

*"You can't fix what you can't measure."*
