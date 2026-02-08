# 04 - Herramientas (Tools)

## ¿Qué son las Tools?

Las **tools** son funciones Python que el agente puede llamar para:
- Obtener información externa (APIs, bases de datos)
- Ejecutar acciones (enviar emails, crear archivos)
- Realizar cálculos complejos

```
Usuario → "¿Qué clima hace en Madrid?"
                    ↓
              ┌─────────┐
              │  Agent  │
              │   LLM   │
              └────┬────┘
                   ↓ decide llamar
              ┌─────────┐
              │  Tool   │
              │ weather │
              └────┬────┘
                   ↓ retorna datos
              ┌─────────┐
              │  Agent  │
              │ responde│
              └─────────┘
                    ↓
Agente → "En Madrid hace 22°C y está soleado"
```

## Crear una Tool Básica

Una tool es simplemente una función Python con **docstring** y **type hints**:

```python
def get_weather(city: str) -> dict:
    """
    Obtiene el clima actual de una ciudad.
    
    Args:
        city: Nombre de la ciudad a consultar.
    
    Returns:
        dict: Información del clima con status y reporte.
    """
    # Simulación - en producción llamarías a una API real
    weather_data = {
        "madrid": "22°C, soleado",
        "barcelona": "20°C, parcialmente nublado",
        "sevilla": "28°C, despejado"
    }
    
    city_lower = city.lower()
    if city_lower in weather_data:
        return {
            "status": "success",
            "report": f"El clima en {city} es: {weather_data[city_lower]}"
        }
    return {
        "status": "error",
        "error_message": f"No tengo datos para {city}"
    }
```

> [!IMPORTANT]
> El **docstring** es crucial. ADK lo usa para explicar al LLM qué hace la función y cómo usarla.

## Registrar Tools en el Agente

```python
from google.adk.agents import Agent

def get_weather(city: str) -> dict:
    """Obtiene el clima de una ciudad."""
    # ... implementación
    pass

def get_time(city: str) -> dict:
    """Obtiene la hora actual en una ciudad."""
    # ... implementación
    pass

root_agent = Agent(
    name="asistente_clima",
    model="gemini-2.0-flash",
    instruction="Ayuda con información del clima y hora.",
    tools=[get_weather, get_time]  # Lista de funciones
)
```

## Ejemplo Completo: Agente Multi-Tool

```python
# weather_agent/agent.py
"""
Agente del clima con múltiples herramientas.
"""
import datetime
import logging
from zoneinfo import ZoneInfo
from google.adk.agents import Agent

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def get_weather(city: str) -> dict:
    """
    Obtiene el clima actual de una ciudad.
    
    Args:
        city: Nombre de la ciudad (ej: Madrid, Barcelona).
    
    Returns:
        dict: Clima con temperatura y condiciones.
    """
    logger.info(f"Consultando clima para: {city}")
    
    weather_db = {
        "madrid": {"temp": 22, "condition": "soleado"},
        "barcelona": {"temp": 20, "condition": "nublado"},
        "new york": {"temp": 15, "condition": "lluvioso"},
    }
    
    city_key = city.lower()
    if city_key in weather_db:
        data = weather_db[city_key]
        return {
            "status": "success",
            "report": f"{city}: {data['temp']}°C, {data['condition']}"
        }
    
    logger.warning(f"Ciudad no encontrada: {city}")
    return {
        "status": "error",
        "error_message": f"No tengo información del clima para {city}"
    }


def get_current_time(city: str) -> dict:
    """
    Obtiene la hora actual en una ciudad.
    
    Args:
        city: Nombre de la ciudad para obtener la hora local.
    
    Returns:
        dict: Hora actual formateada.
    """
    logger.info(f"Consultando hora para: {city}")
    
    timezones = {
        "madrid": "Europe/Madrid",
        "barcelona": "Europe/Madrid",
        "new york": "America/New_York",
        "tokyo": "Asia/Tokyo",
    }
    
    city_key = city.lower()
    if city_key in timezones:
        tz = ZoneInfo(timezones[city_key])
        now = datetime.datetime.now(tz)
        return {
            "status": "success",
            "report": f"En {city} son las {now.strftime('%H:%M:%S')}"
        }
    
    return {
        "status": "error",
        "error_message": f"No tengo zona horaria para {city}"
    }


root_agent = Agent(
    name="weather_time_agent",
    model="gemini-2.0-flash",
    description="Agente que proporciona clima y hora de ciudades.",
    instruction="""
    Eres un asistente útil que proporciona información del clima y hora.
    
    ## Capacidades
    - Consultar el clima actual de ciudades
    - Consultar la hora local de ciudades
    
    ## Reglas
    - Responde siempre en español
    - Si te piden información de una ciudad que no conoces, indícalo
    - Sé conciso y amable
    """,
    tools=[get_weather, get_current_time]
)

logger.info("Weather/Time Agent inicializado con 2 tools")
```

## Mejores Prácticas para Tools

### ✅ Docstrings Descriptivos

```python
def search_products(query: str, max_results: int = 5) -> dict:
    """
    Busca productos en el catálogo.
    
    Args:
        query: Términos de búsqueda (ej: "laptop gaming").
        max_results: Número máximo de resultados (default: 5).
    
    Returns:
        dict: Lista de productos encontrados con nombre y precio.
    """
    pass
```

### ✅ Retornar Diccionarios Estructurados

```python
def get_user_info(user_id: str) -> dict:
    """Obtiene información del usuario."""
    return {
        "status": "success",  # o "error"
        "data": {
            "name": "Juan",
            "email": "juan@example.com"
        }
    }
```

### ✅ Manejar Errores Graciosamente

```python
def call_api(endpoint: str) -> dict:
    """Llama a una API externa."""
    try:
        # ... llamada a API
        return {"status": "success", "data": response}
    except Exception as e:
        logger.error(f"Error en API: {e}")
        return {"status": "error", "error_message": str(e)}
```

## Tools Asíncronas

Para operaciones I/O, usa funciones async:

```python
import aiohttp

async def fetch_data(url: str) -> dict:
    """
    Obtiene datos de una URL.
    
    Args:
        url: URL a consultar.
    
    Returns:
        dict: Datos obtenidos de la URL.
    """
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            data = await response.json()
            return {"status": "success", "data": data}
```

## Próximo Paso

En el siguiente módulo, aprenderás a ejecutar tu agente con las herramientas CLI.

---

[← Anterior](03_llm_agents.md) | [Siguiente: 05 - Ejecutar Agente →](05_ejecutar_agente.md)
