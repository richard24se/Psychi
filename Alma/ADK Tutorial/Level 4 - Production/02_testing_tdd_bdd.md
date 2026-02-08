# 02 - Testing (TDD/BDD)

## ¿Por qué Testing para Agentes?

Los agentes de IA son **no determinísticos**. El mismo input puede producir diferentes outputs. Por eso el testing es crucial:

- **Validar comportamiento** esperado
- **Detectar regresiones** en cambios
- **Documentar** funcionalidad
- **Garantizar** calidad en producción

## Test-Driven Development (TDD)

### Ciclo TDD

```
      ┌─────────────────┐
      │   1. RED        │
      │   Escribir test │
      │   que falla     │
      └────────┬────────┘
               │
      ┌────────▼────────┐
      │   2. GREEN      │
      │   Implementar   │
      │   mínimo        │
      └────────┬────────┘
               │
      ┌────────▼────────┐
      │   3. REFACTOR   │
      │   Mejorar       │
      │   código        │
      └────────┬────────┘
               │
               └──────────→ Repetir
```

### Ejemplo TDD para Agente

```python
# tests/test_weather_agent.py
"""
Tests TDD para agente del clima.
"""
import pytest
from unittest.mock import AsyncMock, patch


class TestWeatherAgent:
    """Tests para el agente del clima."""
    
    @pytest.mark.asyncio
    async def test_get_weather_returns_temperature(self):
        """El agente debe retornar temperatura para ciudad válida."""
        # Arrange
        from weather_agent.agent import root_agent
        
        # Act
        response = await simulate_agent_message(
            root_agent,
            "¿Qué clima hace en Madrid?"
        )
        
        # Assert
        assert "°C" in response or "grados" in response
        assert "Madrid" in response
    
    @pytest.mark.asyncio
    async def test_unknown_city_shows_error(self):
        """El agente debe indicar cuando no conoce una ciudad."""
        from weather_agent.agent import root_agent
        
        response = await simulate_agent_message(
            root_agent,
            "¿Qué clima hace en CiudadInventada123?"
        )
        
        assert "no tengo" in response.lower() or "no disponible" in response.lower()
    
    @pytest.mark.asyncio
    async def test_tool_is_called_for_weather_query(self):
        """El agente debe usar la tool get_weather para consultas de clima."""
        from weather_agent.agent import root_agent
        from weather_agent.tools import get_weather
        
        with patch.object(get_weather, '__call__', wraps=get_weather) as mock:
            await simulate_agent_message(
                root_agent,
                "¿Qué clima hace en Barcelona?"
            )
            
            mock.assert_called_once()
```

### Helper para Simular Mensajes

```python
# tests/helpers.py
"""
Helpers para testing de agentes.
"""
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.genai import types


async def simulate_agent_message(agent, message: str) -> str:
    """
    Simula enviar un mensaje al agente y obtener respuesta.
    
    Args:
        agent: Agente a testear.
        message: Mensaje del usuario.
    
    Returns:
        str: Respuesta del agente.
    """
    session_service = InMemorySessionService()
    session = await session_service.create_session(
        app_name="test",
        user_id="test_user"
    )
    
    runner = Runner(
        agent=agent,
        app_name="test",
        session_service=session_service
    )
    
    user_content = types.Content(
        role="user",
        parts=[types.Part(text=message)]
    )
    
    response_text = ""
    async for event in runner.run_async(
        user_id="test_user",
        session_id=session.id,
        new_message=user_content
    ):
        if event.is_final_response():
            response_text = event.content.parts[0].text
    
    return response_text
```

---

## Behavior-Driven Development (BDD)

BDD usa lenguaje natural para definir tests (Gherkin):

### Ejemplo con Behave

```gherkin
# features/weather_agent.feature

Feature: Agente del Clima
  Como usuario
  Quiero consultar el clima de ciudades
  Para planificar mis actividades

  Scenario: Consultar clima de ciudad conocida
    Given el agente del clima está activo
    When pregunto "¿Qué clima hace en Madrid?"
    Then la respuesta debe incluir temperatura
    And la respuesta debe mencionar "Madrid"

  Scenario: Consultar clima de ciudad desconocida
    Given el agente del clima está activo
    When pregunto "¿Qué clima hace en AlgunLugarInventado?"
    Then la respuesta debe indicar que no tiene información

  Scenario: Consultar hora de una ciudad
    Given el agente del clima está activo
    When pregunto "¿Qué hora es en New York?"
    Then la respuesta debe incluir la hora actual
```

### Steps de Behave

```python
# features/steps/weather_steps.py
"""
Step definitions para BDD del agente del clima.
"""
from behave import given, when, then
from behave.api.async_step import async_run_until_complete
import asyncio


@given('el agente del clima está activo')
def step_agent_active(context):
    from weather_agent.agent import root_agent
    context.agent = root_agent


@when('pregunto "{message}"')
@async_run_until_complete
async def step_ask_question(context, message):
    from tests.helpers import simulate_agent_message
    context.response = await simulate_agent_message(context.agent, message)


@then('la respuesta debe incluir temperatura')
def step_response_has_temperature(context):
    assert "°C" in context.response or "grados" in context.response, \
        f"Response missing temperature: {context.response}"


@then('la respuesta debe mencionar "{text}"')
def step_response_contains(context, text):
    assert text.lower() in context.response.lower(), \
        f"Response missing '{text}': {context.response}"


@then('la respuesta debe indicar que no tiene información')
def step_response_no_info(context):
    keywords = ["no tengo", "no disponible", "no puedo", "desconocida"]
    has_keyword = any(k in context.response.lower() for k in keywords)
    assert has_keyword, f"Expected 'no info' message: {context.response}"
```

---

## Testing de Tools

```python
# tests/test_tools.py
"""
Unit tests para herramientas del agente.
"""
import pytest
from weather_agent.tools import get_weather, get_current_time


class TestWeatherTool:
    """Tests para la tool get_weather."""
    
    def test_known_city_returns_success(self):
        """Ciudades conocidas retornan status success."""
        result = get_weather("Madrid")
        
        assert result["status"] == "success"
        assert "report" in result
    
    def test_unknown_city_returns_error(self):
        """Ciudades desconocidas retornan status error."""
        result = get_weather("CiudadInventada")
        
        assert result["status"] == "error"
        assert "error_message" in result
    
    def test_city_case_insensitive(self):
        """La búsqueda debe ser case insensitive."""
        result1 = get_weather("MADRID")
        result2 = get_weather("madrid")
        result3 = get_weather("Madrid")
        
        assert result1["status"] == result2["status"] == result3["status"]


class TestTimeTool:
    """Tests para la tool get_current_time."""
    
    def test_returns_formatted_time(self):
        """Debe retornar hora formateada."""
        result = get_current_time("Madrid")
        
        assert result["status"] == "success"
        assert ":" in result["report"]  # Formato HH:MM
```

---

## Configuración de Test

```ini
# pytest.ini
[pytest]
asyncio_mode = auto
testpaths = tests
python_files = test_*.py
python_functions = test_*
markers =
    slow: marks tests as slow
    integration: marks tests as integration tests
```

```bash
# Ejecutar tests
pytest tests/ -v

# Solo unit tests
pytest tests/ -v -m "not integration"

# Con coverage
pytest tests/ --cov=my_agent --cov-report=html
```

## Próximo Paso

En el siguiente módulo, aprenderás sobre monitoring y observabilidad.

---

[← Anterior](01_vertex_ai_deploy.md) | [Siguiente: 03 - Monitoring →](03_monitoring.md)
