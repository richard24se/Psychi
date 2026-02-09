# Prometheus & Grafana 📊

> Monitoring y alerting para aplicaciones modernas.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                    Prometheus Stack                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  App ───metrics───→ Prometheus ───query───→ Grafana            │
│   │                      │                      │               │
│   └─ /metrics           TSDB               Dashboards           │
│                          │                                      │
│                    AlertManager → Slack/Email/PagerDuty        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Métricas en FastAPI

```python
# metrics.py
"""Prometheus metrics para FastAPI."""
from prometheus_client import Counter, Histogram, Gauge, generate_latest
from fastapi import FastAPI, Request
from fastapi.responses import Response
import time

app = FastAPI()

# Métricas
REQUEST_COUNT = Counter(
    "http_requests_total",
    "Total HTTP requests",
    ["method", "endpoint", "status"]
)

REQUEST_LATENCY = Histogram(
    "http_request_duration_seconds",
    "Request latency in seconds",
    ["method", "endpoint"],
    buckets=[0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0]
)

ACTIVE_REQUESTS = Gauge(
    "http_requests_active",
    "Number of active requests"
)


@app.middleware("http")
async def metrics_middleware(request: Request, call_next):
    """Middleware para recolectar métricas."""
    ACTIVE_REQUESTS.inc()
    
    start_time = time.time()
    response = await call_next(request)
    duration = time.time() - start_time
    
    REQUEST_COUNT.labels(
        method=request.method,
        endpoint=request.url.path,
        status=response.status_code
    ).inc()
    
    REQUEST_LATENCY.labels(
        method=request.method,
        endpoint=request.url.path
    ).observe(duration)
    
    ACTIVE_REQUESTS.dec()
    return response


@app.get("/metrics")
async def metrics():
    """Endpoint para Prometheus."""
    return Response(generate_latest(), media_type="text/plain")
```

---

## Custom Metrics

```python
# custom_metrics.py
"""Métricas de negocio personalizadas."""
from prometheus_client import Counter, Gauge, Summary

# Métricas de negocio
ORDERS_CREATED = Counter(
    "orders_created_total",
    "Total orders created",
    ["payment_method"]
)

USERS_ACTIVE = Gauge(
    "users_active_current",
    "Currently active users"
)

LLM_TOKENS = Counter(
    "llm_tokens_total",
    "Total LLM tokens used",
    ["model", "type"]  # type: prompt/completion
)

LLM_LATENCY = Summary(
    "llm_request_duration_seconds",
    "LLM request latency"
)


# Uso
def create_order(order, payment_method: str):
    ORDERS_CREATED.labels(payment_method=payment_method).inc()


def track_llm_usage(model: str, prompt_tokens: int, completion_tokens: int):
    LLM_TOKENS.labels(model=model, type="prompt").inc(prompt_tokens)
    LLM_TOKENS.labels(model=model, type="completion").inc(completion_tokens)
```

---

## Prometheus Config

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'fastapi'
    static_configs:
      - targets: ['api:8000']

  - job_name: 'redis'
    static_configs:
      - targets: ['redis-exporter:9121']

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

rule_files:
  - 'alerts.yml'
```

---

## Alertas

```yaml
# alerts.yml
groups:
  - name: api
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
      
      - alert: HighLatency
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 2
        for: 5m
        labels:
          severity: warning
```

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - Métricas en API
- [[Kubernetes Basics]] - Monitoring en K8s
- [[SLI SLO SLA]] - Objetivos de servicio
- [[Software Engineering]] - Índice principal

---

*"If you can't measure it, you can't improve it."*
