# 05 - Best Practices

## Patrones de Diseño para Agentes

### 1. MVC para Agentes

```
┌─────────────────────────────────────────────────────────────┐
│                         Agent MVC                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │   Model     │    │    View     │    │ Controller  │      │
│  │             │    │             │    │             │      │
│  │ - State     │←───│ - Prompts   │←───│ - Agent     │      │
│  │ - Sessions  │    │ - Responses │    │ - Tools     │      │
│  │ - Memory    │    │ - Formatting│    │ - Logic     │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

```python
# Estructura MVC
project/
├── models/
│   ├── state.py        # Definición de estados
│   └── entities.py     # Modelos de datos
├── views/
│   ├── prompts.py      # Templates de prompts
│   └── formatters.py   # Formateo de respuestas
├── controllers/
│   ├── agents.py       # Definición de agentes
│   └── tools.py        # Herramientas
└── main.py
```

### 2. Domain-Driven Design (DDD)

```python
# ddd_structure/
# 
# domains/
# ├── customer/
# │   ├── agent.py          # CustomerAgent
# │   ├── tools.py          # customer-specific tools
# │   └── entities.py       # Customer, Order, etc.
# ├── inventory/
# │   ├── agent.py          # InventoryAgent
# │   ├── tools.py
# │   └── entities.py
# └── shared/
#     ├── events.py         # Domain events
#     └── value_objects.py

# Ejemplo de agente por dominio
class CustomerDomain:
    """Bounded context para Customer."""
    
    agent = Agent(
        name="customer_agent",
        model="gemini-2.0-flash",
        description="Experto en gestión de clientes.",
        instruction="Manejas todas las operaciones de clientes.",
        tools=[get_customer, update_customer, create_order]
    )
```

### 3. Event-Driven Architecture

```python
# events/event_driven.py
"""
Arquitectura Event-Driven para agentes.
"""
import logging
from typing import Callable
from dataclasses import dataclass
from datetime import datetime

logger = logging.getLogger(__name__)


@dataclass
class AgentEvent:
    """Evento del sistema de agentes."""
    type: str
    agent_name: str
    data: dict
    timestamp: datetime = None
    
    def __post_init__(self):
        self.timestamp = self.timestamp or datetime.utcnow()


class EventBus:
    """Bus de eventos para comunicación entre agentes."""
    
    def __init__(self):
        self.subscribers: dict[str, list[Callable]] = {}
    
    def subscribe(self, event_type: str, handler: Callable):
        """Suscribe un handler a un tipo de evento."""
        if event_type not in self.subscribers:
            self.subscribers[event_type] = []
        self.subscribers[event_type].append(handler)
        logger.info(f"Subscribed to {event_type}")
    
    def publish(self, event: AgentEvent):
        """Publica un evento a todos los suscriptores."""
        handlers = self.subscribers.get(event.type, [])
        for handler in handlers:
            try:
                handler(event)
            except Exception as e:
                logger.error(f"Event handler error: {e}")


# Uso
event_bus = EventBus()

def on_customer_created(event: AgentEvent):
    """Handler para evento de cliente creado."""
    logger.info(f"New customer: {event.data['customer_id']}")

event_bus.subscribe("customer.created", on_customer_created)
```

---

## Code Review para Agentes

### Checklist de Review

```markdown
## Agent Code Review Checklist

### Instrucciones
- [ ] ¿Las instrucciones son claras y específicas?
- [ ] ¿Definen el rol y comportamiento esperado?
- [ ] ¿Incluyen formato de respuesta esperado?
- [ ] ¿Manejan casos edge?

### Tools
- [ ] ¿Tienen docstrings completos?
- [ ] ¿Manejan errores graciosamente?
- [ ] ¿Retornan estructuras consistentes?
- [ ] ¿Tienen validación de inputs?

### Seguridad
- [ ] ¿Se validan inputs del usuario?
- [ ] ¿Se sanitizan datos sensibles?
- [ ] ¿Se usan secrets correctamente?
- [ ] ¿Hay rate limiting?

### Performance
- [ ] ¿Se minimiza el uso de tokens?
- [ ] ¿Se usa caching donde aplica?
- [ ] ¿Las tools son eficientes?

### Testing
- [ ] ¿Hay tests unitarios para tools?
- [ ] ¿Hay tests de integración?
- [ ] ¿Se cubren casos edge?
```

---

## SonarQube para Python

### Configuración

```ini
# sonar-project.properties
sonar.projectKey=my-agent-project
sonar.projectName=ADK Agent Project
sonar.projectVersion=1.0

sonar.sources=src
sonar.tests=tests
sonar.python.coverage.reportPaths=coverage.xml
sonar.python.version=3.11

# Excluir archivos generados
sonar.exclusions=**/migrations/**,**/__pycache__/**
```

### Reglas Importantes

| Regla | Severidad | Descripción |
|-------|-----------|-------------|
| `S5331` | Critical | Hardcoded secrets |
| `S1192` | Major | String literals duplicados |
| `S107` | Major | Demasiados parámetros |
| `S1871` | Major | Branches con código idéntico |
| `S5754` | Major | Bare except clause |

### Ejecutar Análisis

```bash
# Instalar scanner
pip install sonar-scanner-cli

# Ejecutar con coverage
pytest --cov=src --cov-report=xml
sonar-scanner
```

---

## Mejores Prácticas de Instrucciones

### ✅ Estructura Clara

```python
instruction = """
# Rol
Eres un asistente de soporte técnico especializado en software.

# Capacidades
- Resolver problemas técnicos
- Explicar conceptos
- Guiar instalaciones

# Reglas
1. Responde siempre en español
2. Sé conciso (max 3 párrafos)
3. Si no sabes, admítelo

# Formato de Respuesta
Usa markdown con headers claros.
"""
```

### ✅ Ejemplos en Instrucciones

```python
instruction = """
Extraes entidades de texto.

## Ejemplos

Input: "Juan García trabaja en Google desde 2020"
Output: {"persona": "Juan García", "empresa": "Google", "año": 2020}

Input: "La reunión es mañana a las 3pm en Madrid"
Output: {"tipo": "reunión", "cuando": "mañana 3pm", "lugar": "Madrid"}
"""
```

---

## Configuración de Producción

```python
# config/production.py
"""
Configuración de producción para agentes.
"""
import os
from dataclasses import dataclass


@dataclass
class ProductionConfig:
    """Configuración de producción."""
    
    # Model
    model: str = "gemini-1.5-pro"  # Más capaz para producción
    
    # Rate Limits
    max_requests_per_minute: int = 60
    max_tokens_per_request: int = 4096
    
    # Timeouts
    request_timeout_seconds: int = 30
    
    # Retry
    max_retries: int = 3
    retry_delay_seconds: float = 1.0
    
    # Logging
    log_level: str = "INFO"
    structured_logging: bool = True
    
    # Security
    enable_input_validation: bool = True
    enable_output_sanitization: bool = True
    
    @classmethod
    def from_env(cls) -> "ProductionConfig":
        """Carga config desde variables de entorno."""
        return cls(
            model=os.getenv("AGENT_MODEL", "gemini-1.5-pro"),
            max_requests_per_minute=int(os.getenv("MAX_REQUESTS_PER_MIN", 60)),
            log_level=os.getenv("LOG_LEVEL", "INFO"),
        )
```

---

## Resumen del Nivel 4

Has aprendido:
1. ✅ Deployment en Vertex AI y Cloud Run
2. ✅ Testing con TDD y BDD
3. ✅ Monitoring y observabilidad
4. ✅ Security y Secure Programming
5. ✅ Best Practices, patrones y Code Review

---

## 🎓 Conclusión del Tutorial

¡Felicitaciones! Has completado el tutorial **ADK Zero to Hero**.

Ahora dominas:
- **Fundamentals**: Agentes, tools, ejecución
- **Core Patterns**: Sessions, memory, workflows
- **Advanced**: Multi-agent, custom agents, MCP/A2A
- **Production**: Deploy, testing, security, best practices

### Recursos Adicionales

- [Documentación Oficial ADK](https://google.github.io/adk-docs/)
- [GitHub ADK](https://github.com/google/adk-python)
- [Vertex AI](https://cloud.google.com/vertex-ai)
- [Google AI Studio](https://aistudio.google.com/)

---

*"El futuro pertenece a quienes construyen agentes."*

[← Anterior](04_security.md) | [Volver al índice](../Guide%20ADK.md)
