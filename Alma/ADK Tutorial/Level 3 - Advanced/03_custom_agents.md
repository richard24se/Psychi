# 03 - Custom Agents

## ¿Por qué Custom Agents?

Los agentes estándar (LLM, Workflow) cubren la mayoría de casos. Pero a veces necesitas:

- **Lógica de control personalizada**
- **Integración con sistemas externos**
- **Validación específica de negocio**
- **Flujos no convencionales**

## BaseAgent

Todos los agentes heredan de `BaseAgent`. Para crear un custom agent, extiende esta clase:

```python
from google.adk.agents import BaseAgent
from google.adk.agents.invocation_context import InvocationContext
from google.genai import types

class MyCustomAgent(BaseAgent):
    """Un agente personalizado con lógica custom."""
    
    async def _run_async_impl(
        self,
        ctx: InvocationContext
    ) -> types.Content:
        """
        Implementa la lógica principal del agente.
        
        Args:
            ctx: Contexto con estado, sesión, etc.
        
        Returns:
            Content: Respuesta del agente.
        """
        # Tu lógica aquí
        response_text = "Mi respuesta personalizada"
        
        return types.Content(
            role="model",
            parts=[types.Part(text=response_text)]
        )
```

## Estructura de un Custom Agent

```python
from google.adk.agents import BaseAgent
from google.adk.agents.invocation_context import InvocationContext
from google.genai import types
import logging

logger = logging.getLogger(__name__)


class ValidatorAgent(BaseAgent):
    """
    Agente que valida datos antes de procesarlos.
    
    Este agente implementa reglas de validación específicas
    que no requieren un LLM.
    """
    
    def __init__(
        self,
        name: str,
        rules: dict,
        **kwargs
    ):
        """
        Inicializa el validador.
        
        Args:
            name: Nombre del agente.
            rules: Diccionario con reglas de validación.
        """
        super().__init__(name=name, **kwargs)
        self.rules = rules
        logger.info(f"ValidatorAgent '{name}' inicializado con {len(rules)} reglas")
    
    async def _run_async_impl(
        self,
        ctx: InvocationContext
    ) -> types.Content:
        """Ejecuta validación de datos."""
        
        # Obtener datos del state
        data = ctx.session.state.get("data_to_validate", {})
        
        # Validar
        errors = []
        for field, rule in self.rules.items():
            value = data.get(field)
            if not rule(value):
                errors.append(f"Campo '{field}' inválido")
        
        # Guardar resultado en state
        ctx.session.state["validation_result"] = {
            "valid": len(errors) == 0,
            "errors": errors
        }
        
        # Responder
        if errors:
            response = f"Validación fallida: {', '.join(errors)}"
        else:
            response = "Validación exitosa"
        
        logger.info(f"Validación completada: {len(errors)} errores")
        
        return types.Content(
            role="model",
            parts=[types.Part(text=response)]
        )
```

## Ejemplo: Circuit Breaker Agent

Implementa el patrón **Circuit Breaker** para manejar fallos:

```python
# circuit_breaker_agent.py
"""
Custom Agent con patrón Circuit Breaker.
"""
import logging
import time
from enum import Enum
from google.adk.agents import BaseAgent
from google.adk.agents.invocation_context import InvocationContext
from google.genai import types

logger = logging.getLogger(__name__)


class CircuitState(Enum):
    """Estados del circuit breaker."""
    CLOSED = "closed"      # Funcionando normal
    OPEN = "open"          # Circuito abierto (bloqueando)
    HALF_OPEN = "half_open"  # Probando recuperación


class CircuitBreakerAgent(BaseAgent):
    """
    Agente con patrón Circuit Breaker.
    
    Protege contra fallos en cascada al cortar conexiones
    cuando un servicio falla repetidamente.
    """
    
    def __init__(
        self,
        name: str,
        wrapped_agent: BaseAgent,
        failure_threshold: int = 3,
        recovery_timeout: int = 30,
        **kwargs
    ):
        """
        Args:
            name: Nombre del agente.
            wrapped_agent: Agente a proteger.
            failure_threshold: Fallos antes de abrir circuito.
            recovery_timeout: Segundos antes de probar recuperación.
        """
        super().__init__(name=name, **kwargs)
        self.wrapped_agent = wrapped_agent
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.last_failure_time = 0
        
        logger.info(f"CircuitBreaker '{name}' protegiendo '{wrapped_agent.name}'")
    
    async def _run_async_impl(
        self,
        ctx: InvocationContext
    ) -> types.Content:
        """Ejecuta con protección de circuit breaker."""
        
        # Verificar estado del circuito
        if self.state == CircuitState.OPEN:
            if time.time() - self.last_failure_time > self.recovery_timeout:
                logger.info("Circuit half-open: probando recuperación")
                self.state = CircuitState.HALF_OPEN
            else:
                logger.warning("Circuit open: bloqueando request")
                return types.Content(
                    role="model",
                    parts=[types.Part(text="Servicio temporalmente no disponible")]
                )
        
        # Intentar ejecutar
        try:
            result = await self.wrapped_agent._run_async_impl(ctx)
            
            # Éxito: resetear contador
            if self.state == CircuitState.HALF_OPEN:
                logger.info("Circuit closed: servicio recuperado")
            self.state = CircuitState.CLOSED
            self.failure_count = 0
            
            return result
            
        except Exception as e:
            logger.error(f"Fallo en agente wrapped: {e}")
            self.failure_count += 1
            self.last_failure_time = time.time()
            
            if self.failure_count >= self.failure_threshold:
                logger.warning(f"Circuit opened después de {self.failure_count} fallos")
                self.state = CircuitState.OPEN
            
            return types.Content(
                role="model",
                parts=[types.Part(text=f"Error: {str(e)}")]
            )
```

## Ejemplo: Cache Aside Agent

Implementa el patrón **Cache Aside**:

```python
# cache_agent.py
"""
Custom Agent con patrón Cache Aside.
"""
import logging
import hashlib
from google.adk.agents import BaseAgent
from google.adk.agents.invocation_context import InvocationContext
from google.genai import types

logger = logging.getLogger(__name__)


class CacheAsideAgent(BaseAgent):
    """
    Agente con patrón Cache Aside.
    
    Cachea respuestas para evitar llamadas repetidas al LLM.
    """
    
    def __init__(
        self,
        name: str,
        wrapped_agent: BaseAgent,
        cache_ttl: int = 3600,
        **kwargs
    ):
        """
        Args:
            name: Nombre del agente.
            wrapped_agent: Agente cuyas respuestas se cachean.
            cache_ttl: Tiempo de vida del cache en segundos.
        """
        super().__init__(name=name, **kwargs)
        self.wrapped_agent = wrapped_agent
        self.cache_ttl = cache_ttl
        self.cache = {}  # En producción, usar Redis
        
        logger.info(f"CacheAside '{name}' con TTL={cache_ttl}s")
    
    def _get_cache_key(self, message: str) -> str:
        """Genera key de cache basada en el mensaje."""
        return hashlib.md5(message.encode()).hexdigest()
    
    async def _run_async_impl(
        self,
        ctx: InvocationContext
    ) -> types.Content:
        """Ejecuta con cache."""
        
        # Obtener mensaje del usuario
        message = ctx.session.events[-1].content.parts[0].text
        cache_key = self._get_cache_key(message)
        
        # Cache hit?
        if cache_key in self.cache:
            logger.info(f"Cache HIT para: {cache_key[:8]}...")
            cached_response = self.cache[cache_key]
            return types.Content(
                role="model",
                parts=[types.Part(text=cached_response)]
            )
        
        # Cache miss: ejecutar agente
        logger.info(f"Cache MISS para: {cache_key[:8]}...")
        result = await self.wrapped_agent._run_async_impl(ctx)
        
        # Guardar en cache
        response_text = result.parts[0].text
        self.cache[cache_key] = response_text
        
        return result
```

## Uso de Custom Agents

```python
# Crear agente base
base_agent = Agent(
    name="llm_agent",
    model="gemini-2.0-flash",
    instruction="Responde preguntas."
)

# Envolver con Circuit Breaker
protected_agent = CircuitBreakerAgent(
    name="protected",
    wrapped_agent=base_agent,
    failure_threshold=3
)

# Envolver con Cache
root_agent = CacheAsideAgent(
    name="cached_protected",
    wrapped_agent=protected_agent
)
```

## Próximo Paso

En el siguiente módulo, aprenderás sobre streaming de respuestas.

---

[← Anterior](02_sub_agents.md) | [Siguiente: 04 - Streaming →](04_streaming.md)
