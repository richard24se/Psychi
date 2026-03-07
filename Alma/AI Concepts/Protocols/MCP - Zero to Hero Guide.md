# MCP - Zero to Hero Guide 🔌

> Model Context Protocol: El estándar para conectar LLMs con el mundo exterior.

---

## ¿Qué es MCP?

**Model Context Protocol (MCP)** es un protocolo abierto creado por Anthropic que estandariza cómo los LLMs se comunican con herramientas y datos externos.

### Antes vs Después

![[MCP Before vs After.canvas]]

> [!IMPORTANT]
> MCP es como **USB para LLMs** - un conector universal. Un protocolo, cualquier LLM, cualquier herramienta.

### ¿Por qué importa?

| Sin MCP | Con MCP |
|---------|--------|
| N×M integraciones custom | 1 protocolo estándar |
| Código repetido por cada LLM | Escribe una vez, funciona con todos |
| Sin descubrimiento de tools | Auto-discovery de capacidades |
| Seguridad ad-hoc | Seguridad built-in |

---

## Arquitectura

![[MCP Architecture.canvas]]

### Componentes Core

| Componente | Descripción | Ejemplo |
|------------|-------------|---------|
| **Host** | Aplicación que ejecuta el LLM | Claude Desktop, Cursor, ADK |
| **Client** | Implementa protocolo MCP | Incluido en host |
| **Server** | Expone capacidades al LLM | Tu código Python |
| **Tools** | Funciones que el LLM puede ejecutar | `search_database()` |
| **Resources** | Datos read-only accesibles | `user://123`, `file://doc.pdf` |
| **Prompts** | Templates reutilizables | `summarize`, `analyze` |

---

## Casos de Uso

### 1. Acceso a Datos

```
LLM ──MCP──→ Database Server ──→ PostgreSQL/MongoDB
LLM ──MCP──→ File Server ──→ Local/S3 files
LLM ──MCP──→ API Server ──→ REST/GraphQL APIs
```

### 2. Herramientas de Desarrollo

| Caso | Server MCP |
|------|------------|
| GitHub | Crear PRs, issues, branches |
| Slack | Leer/enviar mensajes |
| Notion | Consultar documentos |
| Jira | Gestión de tickets |

### 3. Automatización

- **DevOps:** CI/CD, deploy, monitoring
- **Data:** ETL, análisis, reportes
- **Business:** CRM, ERP, facturación

---

## FastMCP - El Framework Pythónico

FastMCP es la forma más fácil de crear MCP servers en Python.

### Instalación

```bash
# Con pip
pip install fastmcp

# Con uv (recomendado)
uv pip install fastmcp
```

---

## Tu Primer MCP Server

```python
# server.py
"""Mi primer MCP server con FastMCP."""
from fastmcp import FastMCP
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# 1. Crear instancia
mcp = FastMCP("mi-primer-server")


# 2. Definir un Tool
@mcp.tool()
def saludar(nombre: str) -> str:
    """
    Saluda a una persona.
    
    Args:
        nombre: Nombre de la persona a saludar.
    
    Returns:
        str: Mensaje de saludo.
    """
    logger.info(f"Saludando a {nombre}")
    return f"¡Hola, {nombre}! Bienvenido al mundo de MCP."


# 3. Ejecutar
if __name__ == "__main__":
    mcp.run()
```

### Ejecutar

```bash
# Desarrollo
python server.py

# Con debug
fastmcp dev server.py
```

---

## Tools Avanzados

### Con Tipos Complejos

```python
from fastmcp import FastMCP
from pydantic import BaseModel, Field
from typing import Optional
from datetime import datetime


mcp = FastMCP("database-server")


class Usuario(BaseModel):
    """Modelo de usuario."""
    id: int
    nombre: str
    email: str
    activo: bool = True
    creado: datetime = Field(default_factory=datetime.now)


# Tool con tipo de retorno estructurado
@mcp.tool()
async def buscar_usuario(user_id: int) -> Usuario:
    """
    Busca un usuario por ID.
    
    Args:
        user_id: ID del usuario a buscar.
    
    Returns:
        Usuario: Datos del usuario encontrado.
    """
    # Simular búsqueda en DB
    return Usuario(
        id=user_id,
        nombre="Juan García",
        email="juan@example.com"
    )


@mcp.tool()
async def listar_usuarios(
    activos: bool = True,
    limite: int = 10
) -> list[Usuario]:
    """
    Lista usuarios con filtros.
    
    Args:
        activos: Filtrar solo usuarios activos.
        limite: Cantidad máxima de resultados.
    """
    # Simular lista
    usuarios = [
        Usuario(id=i, nombre=f"Usuario {i}", email=f"user{i}@example.com")
        for i in range(1, limite + 1)
    ]
    return usuarios
```

### Tool con Dependencias Externas

```python
import httpx
from fastmcp import FastMCP


mcp = FastMCP("weather-server")


@mcp.tool()
async def obtener_clima(ciudad: str) -> dict:
    """
    Obtiene el clima actual de una ciudad.
    
    Args:
        ciudad: Nombre de la ciudad.
    
    Returns:
        dict: Datos del clima.
    """
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://api.openweathermap.org/data/2.5/weather",
            params={
                "q": ciudad,
                "appid": os.getenv("WEATHER_API_KEY"),
                "units": "metric"
            }
        )
        data = response.json()
        
        return {
            "ciudad": ciudad,
            "temperatura": data["main"]["temp"],
            "descripcion": data["weather"][0]["description"],
            "humedad": data["main"]["humidity"]
        }
```

---

## Resources (Datos Read-Only)

Resources permiten al LLM acceder a datos sin ejecutar código.

```python
from fastmcp import FastMCP
import json


mcp = FastMCP("config-server")


# Resource estático
@mcp.resource("config://app")
def get_app_config() -> str:
    """Configuración de la aplicación."""
    config = {
        "version": "1.0.0",
        "environment": "production",
        "features": ["auth", "api", "dashboard"]
    }
    return json.dumps(config, indent=2)


# Resource dinámico con parámetro
@mcp.resource("user://{user_id}/profile")
def get_user_profile(user_id: str) -> str:
    """
    Perfil del usuario.
    
    Args:
        user_id: ID del usuario.
    """
    return json.dumps({
        "id": user_id,
        "name": "Juan García",
        "role": "admin"
    })


# Resource de archivo
@mcp.resource("file://{path}")
async def read_file(path: str) -> str:
    """Lee contenido de un archivo."""
    with open(path, "r") as f:
        return f.read()
```

---

## Prompts (Templates Reutilizables)

Prompts son mensajes pre-definidos que el LLM puede usar.

```python
from fastmcp import FastMCP
from fastmcp.prompts import Prompt, Message


mcp = FastMCP("prompts-server")


@mcp.prompt()
def analizar_codigo(codigo: str, lenguaje: str = "python") -> list[Message]:
    """
    Prompt para análisis de código.
    
    Args:
        codigo: Código a analizar.
        lenguaje: Lenguaje de programación.
    """
    return [
        Message(
            role="user",
            content=f"""Analiza el siguiente código {lenguaje}:

```{lenguaje}
{codigo}
```

Proporciona:
1. Resumen de lo que hace
2. Posibles bugs o problemas
3. Sugerencias de mejora
4. Complejidad (O notation)
"""
        )
    ]


@mcp.prompt()
def resumir_documento(documento: str, max_palabras: int = 100) -> list[Message]:
    """Prompt para resumir documentos."""
    return [
        Message(
            role="user",
            content=f"Resume el siguiente documento en máximo {max_palabras} palabras:\n\n{documento}"
        )
    ]
```

---

## Configurar en Claude Desktop

```json
// claude_desktop_config.json (macOS/Linux)
// ~/.config/Claude/claude_desktop_config.json
// (Windows) %APPDATA%\Claude\claude_desktop_config.json

{
  "mcpServers": {
    "mi-servidor": {
      "command": "python",
      "args": ["C:/ruta/a/server.py"],
      "env": {
        "DATABASE_URL": "postgresql://...",
        "API_KEY": "sk-..."
      }
    },
    "weather": {
      "command": "uv",
      "args": ["run", "fastmcp", "run", "weather_server.py"],
      "env": {
        "WEATHER_API_KEY": "tu-api-key"
      }
    }
  }
}
```

---

## Server con Base de Datos Real

```python
# db_server.py
"""MCP Server con PostgreSQL."""
from fastmcp import FastMCP
import asyncpg
import os
import logging

logger = logging.getLogger(__name__)

mcp = FastMCP("database-server")

# Pool de conexiones
pool = None


@mcp.on_startup
async def startup():
    """Inicializa pool de conexiones."""
    global pool
    pool = await asyncpg.create_pool(
        os.getenv("DATABASE_URL"),
        min_size=5,
        max_size=20
    )
    logger.info("Database pool initialized")


@mcp.on_shutdown
async def shutdown():
    """Cierra pool de conexiones."""
    if pool:
        await pool.close()
    logger.info("Database pool closed")


@mcp.tool()
async def ejecutar_query(query: str) -> list[dict]:
    """
    Ejecuta una query SQL (solo SELECT).
    
    Args:
        query: Query SQL a ejecutar.
    
    Returns:
        list[dict]: Resultados de la query.
    """
    # Validación de seguridad
    query_lower = query.lower().strip()
    if not query_lower.startswith("select"):
        raise ValueError("Solo se permiten queries SELECT")
    
    async with pool.acquire() as conn:
        rows = await conn.fetch(query)
        return [dict(row) for row in rows]


@mcp.tool()
async def describir_tabla(tabla: str) -> dict:
    """
    Obtiene schema de una tabla.
    
    Args:
        tabla: Nombre de la tabla.
    """
    async with pool.acquire() as conn:
        columns = await conn.fetch("""
            SELECT column_name, data_type, is_nullable
            FROM information_schema.columns
            WHERE table_name = $1
        """, tabla)
        
        return {
            "tabla": tabla,
            "columnas": [dict(c) for c in columns]
        }
```

---

## Composición de Servers

FastMCP permite componer múltiples servers en un gateway unificado:

![[MCP Server Composition.canvas]]

```python
from fastmcp import FastMCP

# Server principal
main = FastMCP("main-server")

# Sub-servers
from database_server import db_mcp
from weather_server import weather_mcp
from file_server import file_mcp

# Componer
main.mount("/db", db_mcp)
main.mount("/weather", weather_mcp)
main.mount("/files", file_mcp)

# El LLM puede acceder a todos:
# - /db/ejecutar_query
# - /weather/obtener_clima
# - /files/read_file
```

---

## Testing

```python
# test_server.py
import pytest
from fastmcp.testing import MCPTestClient
from server import mcp


@pytest.fixture
def client():
    return MCPTestClient(mcp)


async def test_saludar(client):
    """Test del tool saludar."""
    result = await client.call_tool("saludar", {"nombre": "Juan"})
    assert "Hola, Juan" in result


async def test_buscar_usuario(client):
    """Test de búsqueda de usuario."""
    result = await client.call_tool("buscar_usuario", {"user_id": 1})
    assert result["id"] == 1
    assert "nombre" in result


async def test_resource(client):
    """Test de resource."""
    content = await client.read_resource("config://app")
    config = json.loads(content)
    assert "version" in config
```

---

## Seguridad

```python
from fastmcp import FastMCP
from fastmcp.security import require_auth, rate_limit


mcp = FastMCP("secure-server")


# Autenticación
@mcp.tool()
@require_auth(token_env="MCP_AUTH_TOKEN")
async def operacion_sensible(data: str) -> str:
    """Operación que requiere autenticación."""
    return f"Procesado: {data}"


# Rate limiting
@mcp.tool()
@rate_limit(calls=10, period=60)  # 10 calls/minuto
async def api_externa(query: str) -> dict:
    """API con rate limit."""
    # ...
    pass
```

---

## Deployment

### Docker

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "server.py"]
```

### Supervisor

```bash
# Ejecutar como servicio
fastmcp install server.py --name mi-mcp-server
```

---

## Comparación MCP vs Alternativas

| Feature | MCP | Function Calling | LangChain Tools |
|---------|-----|------------------|-----------------|
| Estándar abierto | ✅ | ❌ (vendor) | ❌ |
| Multi-LLM | ✅ | Parcial | ✅ |
| Resources | ✅ | ❌ | ❌ |
| Prompts | ✅ | ❌ | ✅ |
| Streaming | ✅ | Parcial | ✅ |

---

## Learning Path

| Paso | Tema | Tiempo |
|------|------|--------|
| 1 | Crear primer server con `@mcp.tool()` | 30 min |
| 2 | Agregar Resources y Prompts | 30 min |
| 3 | Conectar con Claude Desktop | 15 min |
| 4 | Server con DB real (asyncpg) | 1 hora |
| 5 | Composición de servers | 30 min |
| 6 | Testing y seguridad | 1 hora |
| 7 | Deploy con Docker | 30 min |

---

## Recursos

- [Especificación MCP](https://spec.modelcontextprotocol.io/)
- [FastMCP Docs](https://gofastmcp.com/)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [MCP Servers Directory](https://github.com/modelcontextprotocol/servers)

---

## Conceptos Relacionados

- [[MCP Protocol]] - Resumen rápido
- [[A2A Protocol]] - Agent to Agent
- [[ADK Tutorial/Level 3 - Advanced/05_mcp_y_a2a]] - MCP en ADK
- [[Tool Use Patterns]] - Patrones de herramientas
- [[AI Concepts]] - Índice principal

---

*"MCP: One protocol to connect them all."*
