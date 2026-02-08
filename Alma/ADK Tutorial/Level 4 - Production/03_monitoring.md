# 03 - Monitoring

## ¿Por qué Monitorear Agentes?

Los agentes en producción necesitan observabilidad para:

- **Detectar fallos** temprano
- **Medir performance** (latencia, throughput)
- **Optimizar costos** (tokens usados)
- **Entender comportamiento** (qué tools se usan)

## Métricas Clave

| Métrica | Descripción | Target |
|---------|-------------|--------|
| **Latency P50/P99** | Tiempo de respuesta | < 2s / < 5s |
| **Success Rate** | % de requests exitosos | > 99% |
| **Token Usage** | Tokens por request | Depende del caso |
| **Tool Success Rate** | % de tools exitosos | > 95% |
| **Error Rate** | % de errores | < 1% |

## Logging Estructurado

```python
# logging_config.py
"""
Configuración de logging estructurado para agentes.
"""
import logging
import json
from datetime import datetime


class StructuredFormatter(logging.Formatter):
    """Formatter que produce JSON estructurado."""
    
    def format(self, record):
        log_data = {
            "timestamp": datetime.utcnow().isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
            "module": record.module,
            "function": record.funcName,
            "line": record.lineno
        }
        
        # Agregar campos extra si existen
        if hasattr(record, 'user_id'):
            log_data['user_id'] = record.user_id
        if hasattr(record, 'session_id'):
            log_data['session_id'] = record.session_id
        if hasattr(record, 'agent_name'):
            log_data['agent_name'] = record.agent_name
        if hasattr(record, 'tool_name'):
            log_data['tool_name'] = record.tool_name
        if hasattr(record, 'latency_ms'):
            log_data['latency_ms'] = record.latency_ms
            
        return json.dumps(log_data)


def setup_logging():
    """Configura logging estructurado."""
    handler = logging.StreamHandler()
    handler.setFormatter(StructuredFormatter())
    
    logging.basicConfig(
        level=logging.INFO,
        handlers=[handler]
    )
```

## Instrumentación de Agentes

```python
# instrumented_agent.py
"""
Agente instrumentado con métricas.
"""
import time
import logging
from functools import wraps
from google.adk.agents import Agent

logger = logging.getLogger(__name__)


def instrument_tool(tool_func):
    """Decorator para instrumentar tools."""
    @wraps(tool_func)
    def wrapper(*args, **kwargs):
        start_time = time.time()
        tool_name = tool_func.__name__
        
        try:
            result = tool_func(*args, **kwargs)
            latency_ms = (time.time() - start_time) * 1000
            
            logger.info(
                f"Tool {tool_name} completed",
                extra={
                    'tool_name': tool_name,
                    'latency_ms': latency_ms,
                    'status': 'success'
                }
            )
            return result
            
        except Exception as e:
            latency_ms = (time.time() - start_time) * 1000
            logger.error(
                f"Tool {tool_name} failed: {e}",
                extra={
                    'tool_name': tool_name,
                    'latency_ms': latency_ms,
                    'status': 'error',
                    'error': str(e)
                }
            )
            raise
    
    return wrapper


# Uso
@instrument_tool
def get_weather(city: str) -> dict:
    """Obtiene el clima con instrumentación."""
    # ... implementación
    pass
```

## OpenTelemetry Integration

```python
# otel_setup.py
"""
Configuración de OpenTelemetry para tracing.
"""
from opentelemetry import trace
from opentelemetry.exporter.cloud_trace import CloudTraceSpanExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

def setup_tracing(project_id: str):
    """Configura OpenTelemetry con Cloud Trace."""
    
    # Crear exporter
    exporter = CloudTraceSpanExporter(project_id=project_id)
    
    # Configurar provider
    provider = TracerProvider()
    provider.add_span_processor(BatchSpanProcessor(exporter))
    
    # Registrar
    trace.set_tracer_provider(provider)
    
    return trace.get_tracer(__name__)


# Uso en agente
tracer = setup_tracing("mi-proyecto")

async def handle_message(message: str, user_id: str):
    """Handler con tracing."""
    with tracer.start_as_current_span("handle_message") as span:
        span.set_attribute("user_id", user_id)
        span.set_attribute("message_length", len(message))
        
        # Procesar mensaje...
        response = await agent.run(message)
        
        span.set_attribute("response_length", len(response))
        return response
```

## Dashboard de Métricas

### Cloud Monitoring (GCP)

```python
# metrics.py
"""
Métricas custom para Cloud Monitoring.
"""
from google.cloud import monitoring_v3
import time


class AgentMetrics:
    """Recolector de métricas para agentes."""
    
    def __init__(self, project_id: str):
        self.client = monitoring_v3.MetricServiceClient()
        self.project_name = f"projects/{project_id}"
    
    def record_latency(self, agent_name: str, latency_ms: float):
        """Registra latencia de respuesta."""
        series = monitoring_v3.TimeSeries()
        series.metric.type = "custom.googleapis.com/agent/latency"
        series.metric.labels["agent_name"] = agent_name
        
        point = monitoring_v3.Point()
        point.value.double_value = latency_ms
        point.interval.end_time.seconds = int(time.time())
        
        series.points = [point]
        
        self.client.create_time_series(
            name=self.project_name,
            time_series=[series]
        )
    
    def record_token_usage(self, agent_name: str, tokens: int):
        """Registra uso de tokens."""
        series = monitoring_v3.TimeSeries()
        series.metric.type = "custom.googleapis.com/agent/tokens"
        series.metric.labels["agent_name"] = agent_name
        
        point = monitoring_v3.Point()
        point.value.int64_value = tokens
        point.interval.end_time.seconds = int(time.time())
        
        series.points = [point]
        
        self.client.create_time_series(
            name=self.project_name,
            time_series=[series]
        )
```

## Alertas

```yaml
# alerting-policy.yaml
displayName: "Agent Error Rate Alert"
conditions:
  - displayName: "Error rate > 1%"
    conditionThreshold:
      filter: 'metric.type="custom.googleapis.com/agent/errors"'
      comparison: COMPARISON_GT
      thresholdValue: 0.01
      duration: "300s"
      aggregations:
        - alignmentPeriod: "60s"
          perSeriesAligner: ALIGN_RATE
notificationChannels:
  - "projects/mi-proyecto/notificationChannels/xxx"
```

## Próximo Paso

En el siguiente módulo, aprenderás sobre seguridad y secure programming.

---

[← Anterior](02_testing_tdd_bdd.md) | [Siguiente: 04 - Security →](04_security.md)
