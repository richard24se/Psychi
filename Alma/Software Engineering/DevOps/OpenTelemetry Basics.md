# OpenTelemetry Basics 📡

> Observabilidad: traces, metrics, logs.

---

## Conceptos

```
┌─────────────────────────────────────────────────────────────────┐
│                    OpenTelemetry                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Traces         │  Metrics         │  Logs                      │
│  ──────         │  ───────         │  ────                      │
│  Request flow   │  Counters, gauges│  Events                   │
│  Latency        │  Histograms      │  Structured               │
│  Dependencies   │  Rate, duration  │  Contextual               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Setup

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter


# Setup
provider = TracerProvider()
processor = BatchSpanProcessor(OTLPSpanExporter(endpoint="localhost:4317"))
provider.add_span_processor(processor)
trace.set_tracer_provider(provider)

tracer = trace.get_tracer(__name__)
```

---

## Tracing

```python
@tracer.start_as_current_span("process_order")
def process_order(order_id: str):
    span = trace.get_current_span()
    span.set_attribute("order.id", order_id)
    
    with tracer.start_as_current_span("validate"):
        validate(order_id)
    
    with tracer.start_as_current_span("save"):
        save(order_id)
```

---

## FastAPI Instrumentation

```python
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor


FastAPIInstrumentor.instrument_app(app)
```

---

## Conceptos Relacionados

- [[Prometheus Grafana]] - Metrics
- [[Logging Best Practices]] - Logs
- [[Health Checks]] - Monitoring
- [[Software Engineering]] - Índice

---

*"Observe everything, understand everything."*
