# MCP - Model Context Protocol 🔌

> Protocolo para conectar LLMs con herramientas externas.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                    MCP Architecture                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Host App (Claude Desktop)                                      │
│       ↓                                                         │
│  MCP Client ←──JSON-RPC──→ MCP Server                          │
│                              ↓                                  │
│                          Resources                              │
│                          Tools                                  │
│                          Prompts                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Server

```python
# mcp_server.py
from mcp.server import MCPServer
from mcp.types import Tool, Resource


server = MCPServer("my-server")


@server.tool("search_database")
async def search_database(query: str) -> str:
    """Busca en la base de datos."""
    results = await db.search(query)
    return json.dumps(results)


@server.resource("user://{user_id}")
async def get_user(user_id: str) -> dict:
    """Obtiene información de usuario."""
    return await db.get_user(user_id)


if __name__ == "__main__":
    server.run()
```

---

## Config

```json
{
  "mcpServers": {
    "my-server": {
      "command": "python",
      "args": ["mcp_server.py"],
      "env": {
        "DATABASE_URL": "postgres://..."
      }
    }
  }
}
```

---

## Conceptos Relacionados

- [[A2A Protocol]] - Agent to Agent
- [[Tool Use Patterns]] - Uso de tools
- [[LangGraph Multi-Agent]] - Orquestación
- [[AI Concepts]] - Índice

---

*"Connect LLMs to the world."*
