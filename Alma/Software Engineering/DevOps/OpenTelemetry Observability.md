# OpenTelemetry Observability 🔭

> Observabilidad unificada: traces, metrics, logs.

---

## Tres Pilares

| Pilar | Qué | Herramienta |
|-------|-----|-------------|
| Traces | Request flow | Jaeger, Tempo |
| Metrics | Counters, gauges | Prometheus |
| Logs | Events | ELK, Loki |

---

## Python Auto-Instrumentation

```bash
pip install opentelemetry-distro opentelemetry-exporter-otlp
opentelemetry-bootstrap -a install

# Run
opentelemetry-instrument \
    --service_name my-service \
    --traces_exporter otlp \
    --metrics_exporter otlp \
    python app.py
```

---

## Manual Instrumentation

```python
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

@tracer.start_as_current_span("process_order")
def process_order(order_id: str):
    span = trace.get_current_span()
    span.set_attribute("order.id", order_id)
    
    with tracer.start_as_current_span("validate"):
        validate_order(order_id)
    
    with tracer.start_as_current_span("charge"):
        charge_payment(order_id)
```

---

## Conceptos Relacionados

- [[Prometheus and Grafana]] - Metrics
- [[ELK Stack]] - Logs
- [[Cloud Monitoring and Alerting]] - Cloud monitoring

---

*"Observability: understand your systems in production."*
