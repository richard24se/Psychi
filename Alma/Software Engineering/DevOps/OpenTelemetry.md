# OpenTelemetry 🔭

> Observabilidad: traces, metrics, logs.

---

## Instalación

```bash
pip install opentelemetry-api opentelemetry-sdk opentelemetry-exporter-otlp
pip install opentelemetry-instrumentation-fastapi
```

---

## Configuración

```python
# telemetry.py
from opentelemetry import trace, metrics
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.resources import Resource
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace.export import BatchSpanProcessor


resource = Resource.create({"service.name": "my-api"})

# Traces
trace_provider = TracerProvider(resource=resource)
trace_provider.add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter(endpoint="localhost:4317"))
)
trace.set_tracer_provider(trace_provider)

tracer = trace.get_tracer(__name__)
```

---

## Instrumentación

```python
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.httpx import HTTPXClientInstrumentor

app = FastAPI()

# Auto-instrumentación
FastAPIInstrumentor.instrument_app(app)
HTTPXClientInstrumentor().instrument()


# Manual
@app.get("/users/{user_id}")
async def get_user(user_id: str):
    with tracer.start_as_current_span("get_user") as span:
        span.set_attribute("user.id", user_id)
        user = await db.get_user(user_id)
        return user
```

---

## Métricas

```python
from opentelemetry import metrics

meter = metrics.get_meter(__name__)

request_counter = meter.create_counter(
    "requests_total",
    description="Total requests"
)

request_counter.add(1, {"endpoint": "/users", "method": "GET"})
```

---

## Conceptos Relacionados

- [[Prometheus Grafana]] - Métricas
- [[Jaeger Tracing]] - Tracing
- [[Logging Best Practices]] - Logs
- [[Software Engineering]] - Índice

---

*"Traces, metrics, logs - unified."*
