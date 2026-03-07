# MCP - Model Context Protocol 🔌

> Protocolo para conectar LLMs con herramientas externas.

> [!TIP]
> Para una guía completa Zero to Hero, ver [[MCP - Zero to Hero Guide]].

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                    MCP Architecture                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Host App (Claude Desktop, Cursor, ADK)                         │
│       ↓                                                         │
│  MCP Client ←──JSON-RPC──→ MCP Server                          │
│                              ↓                                  │
│                          Resources (datos read-only)            │
│                          Tools (funciones ejecutables)          │
│                          Prompts (templates)                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Quick Start con FastMCP

```python
# server.py
from fastmcp import FastMCP

mcp = FastMCP("mi-server")


@mcp.tool()
def buscar(query: str) -> str:
    """Busca en la base de datos."""
    return f"Resultados para: {query}"


@mcp.resource("config://app")
def get_config() -> str:
    """Configuración de la app."""
    return '{"version": "1.0"}'


if __name__ == "__main__":
    mcp.run()
```

---

## Configurar en Claude Desktop

```json
{
  "mcpServers": {
    "mi-server": {
      "command": "python",
      "args": ["server.py"],
      "env": {
        "DATABASE_URL": "postgres://..."
      }
    }
  }
}
```

---

## Componentes

| Componente | Descripción |
|------------|-------------|
| **Tools** | Funciones que el LLM puede ejecutar |
| **Resources** | Datos read-only (URIs) |
| **Prompts** | Templates de mensajes reutilizables |

---

## Conceptos Relacionados

- [[MCP - Zero to Hero Guide]] - Guía completa
- [[A2A Protocol]] - Agent to Agent
- [[Tool Use Patterns]] - Uso de tools
- [[ADK Tutorial/Level 3 - Advanced/05_mcp_y_a2a]] - MCP en ADK
- [[AI Concepts]] - Índice

---

*"Connect LLMs to the world."*

