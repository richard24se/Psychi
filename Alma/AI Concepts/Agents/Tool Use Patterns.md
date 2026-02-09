# Tool Use Patterns 🛠️

> Patrones para que los LLMs interactúen con el mundo exterior.

---

## Contenido

1. [Concepto](#concepto)
2. [Function Calling](#function-calling)
3. [Patrones de Uso](#patrones-de-uso)
4. [Best Practices](#best-practices)

---

## Concepto

**Tool Use** permite a los LLMs ejecutar funciones, acceder a APIs y obtener información en tiempo real.

```
┌─────────────────────────────────────────────────────────────────┐
│                         Tool Use Flow                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   User: "¿Cuál es el clima en Madrid?"                          │
│                    │                                             │
│                    ▼                                             │
│   ┌─────────────────────────────────────┐                       │
│   │              LLM                     │                       │
│   │  "Necesito usar get_weather tool"   │                       │
│   └─────────────────────────────────────┘                       │
│                    │                                             │
│                    ▼                                             │
│   ┌─────────────────────────────────────┐                       │
│   │           Tool Executor              │                       │
│   │  get_weather(city="Madrid")         │                       │
│   └─────────────────────────────────────┘                       │
│                    │                                             │
│                    ▼                                             │
│   ┌─────────────────────────────────────┐                       │
│   │              LLM                     │                       │
│   │  "El clima en Madrid es 22°C..."    │                       │
│   └─────────────────────────────────────┘                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Function Calling

### OpenAI Format

```python
# tools/openai_tools.py
"""Tools con formato OpenAI."""
import json
import logging
from openai import OpenAI

logger = logging.getLogger(__name__)
client = OpenAI()


# Definir tools
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Obtiene el clima actual de una ciudad",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "Nombre de la ciudad"
                    },
                    "units": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"],
                        "description": "Unidades de temperatura"
                    }
                },
                "required": ["city"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "search_web",
            "description": "Busca información en internet",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {
                        "type": "string",
                        "description": "Término de búsqueda"
                    }
                },
                "required": ["query"]
            }
        }
    }
]


# Implementaciones reales
def get_weather(city: str, units: str = "celsius") -> dict:
    """Obtiene clima de una ciudad."""
    # Simular API call
    return {
        "city": city,
        "temperature": 22,
        "units": units,
        "condition": "soleado"
    }


def search_web(query: str) -> dict:
    """Busca en internet."""
    # Simular búsqueda
    return {
        "query": query,
        "results": ["Resultado 1", "Resultado 2"]
    }


# Mapeo de funciones
FUNCTION_MAP = {
    "get_weather": get_weather,
    "search_web": search_web
}


def run_conversation(user_message: str) -> str:
    """
    Ejecuta conversación con tools.
    
    Args:
        user_message: Mensaje del usuario.
    
    Returns:
        str: Respuesta final.
    """
    messages = [{"role": "user", "content": user_message}]
    
    # Primera llamada
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=messages,
        tools=tools,
        tool_choice="auto"
    )
    
    assistant_message = response.choices[0].message
    
    # Si no hay tool calls, retornar respuesta
    if not assistant_message.tool_calls:
        return assistant_message.content
    
    # Ejecutar cada tool call
    messages.append(assistant_message)
    
    for tool_call in assistant_message.tool_calls:
        function_name = tool_call.function.name
        function_args = json.loads(tool_call.function.arguments)
        
        logger.info(f"Calling: {function_name}({function_args})")
        
        # Ejecutar función
        function = FUNCTION_MAP[function_name]
        result = function(**function_args)
        
        # Agregar resultado
        messages.append({
            "role": "tool",
            "tool_call_id": tool_call.id,
            "content": json.dumps(result)
        })
    
    # Segunda llamada con resultados
    final_response = client.chat.completions.create(
        model="gpt-4o",
        messages=messages
    )
    
    return final_response.choices[0].message.content


# Uso
response = run_conversation("¿Cómo está el clima en Madrid?")
print(response)
# "El clima en Madrid es de 22°C y está soleado."
```

### Google/Gemini Format

```python
# tools/gemini_tools.py
"""Tools con formato Google Gemini."""
import google.generativeai as genai
import logging

logger = logging.getLogger(__name__)


# Definir tools como funciones Python
def search_database(query: str, limit: int = 10) -> list:
    """
    Busca en la base de datos.
    
    Args:
        query: Término de búsqueda.
        limit: Máximo de resultados.
    
    Returns:
        list: Resultados encontrados.
    """
    logger.info(f"Searching: {query} (limit: {limit})")
    return [{"id": 1, "content": f"Resultado para '{query}'"}]


def send_email(to: str, subject: str, body: str) -> dict:
    """
    Envía un email.
    
    Args:
        to: Destinatario.
        subject: Asunto.
        body: Cuerpo del mensaje.
    
    Returns:
        dict: Confirmación de envío.
    """
    logger.info(f"Sending email to {to}")
    return {"success": True, "message_id": "abc123"}


# Crear modelo con tools
model = genai.GenerativeModel(
    model_name="gemini-1.5-pro",
    tools=[search_database, send_email]
)

chat = model.start_chat(enable_automatic_function_calling=True)

# El modelo llamará automáticamente las funciones
response = chat.send_message("Busca información sobre Python y envíala a user@email.com")
print(response.text)
```

---

## Patrones de Uso

### 1. Single Tool

Un tool simple para una tarea específica:

```python
# patterns/single_tool.py
"""Patrón de tool único."""

calculator_tool = {
    "type": "function",
    "function": {
        "name": "calculate",
        "description": "Evalúa expresiones matemáticas",
        "parameters": {
            "type": "object",
            "properties": {
                "expression": {
                    "type": "string",
                    "description": "Expresión matemática, ej: '2 + 3 * 4'"
                }
            },
            "required": ["expression"]
        }
    }
}
```

### 2. Tool Composition

Combinar tools para tareas complejas:

```python
# patterns/composition.py
"""Tools compuestos para flujos complejos."""

research_tools = [
    {
        "type": "function",
        "function": {
            "name": "search_papers",
            "description": "Busca papers académicos",
            "parameters": {...}
        }
    },
    {
        "type": "function",
        "function": {
            "name": "summarize_paper",
            "description": "Resume un paper",
            "parameters": {...}
        }
    },
    {
        "type": "function",
        "function": {
            "name": "compare_papers",
            "description": "Compara múltiples papers",
            "parameters": {...}
        }
    }
]

# El LLM puede encadenar: search → summarize → compare
```

### 3. Parallel Tool Calls

Ejecutar múltiples tools en paralelo:

```python
# patterns/parallel.py
"""Ejecución paralela de tools."""
import asyncio
import logging

logger = logging.getLogger(__name__)


async def execute_tools_parallel(tool_calls: list) -> list:
    """
    Ejecuta múltiples tools en paralelo.
    
    Args:
        tool_calls: Lista de tool calls del LLM.
    
    Returns:
        list: Resultados de cada tool.
    """
    async def execute_single(tool_call):
        function_name = tool_call.function.name
        args = json.loads(tool_call.function.arguments)
        
        logger.info(f"Executing: {function_name}")
        
        function = ASYNC_FUNCTION_MAP[function_name]
        result = await function(**args)
        
        return {
            "tool_call_id": tool_call.id,
            "result": result
        }
    
    # Ejecutar todos en paralelo
    tasks = [execute_single(tc) for tc in tool_calls]
    results = await asyncio.gather(*tasks)
    
    return results
```

### 4. Tool with Confirmation

Pedir confirmación antes de ejecutar:

```python
# patterns/confirmation.py
"""Tools que requieren confirmación."""
import logging

logger = logging.getLogger(__name__)


class ConfirmableToolExecutor:
    """Ejecuta tools con confirmación del usuario."""
    
    DANGEROUS_TOOLS = {"delete_file", "send_email", "execute_code"}
    
    def execute(self, tool_call, auto_confirm: bool = False) -> dict:
        """
        Ejecuta tool con posible confirmación.
        
        Args:
            tool_call: Tool call del LLM.
            auto_confirm: Si confirmar automáticamente.
        
        Returns:
            dict: Resultado o rechazo.
        """
        function_name = tool_call.function.name
        
        if function_name in self.DANGEROUS_TOOLS and not auto_confirm:
            logger.warning(f"Dangerous tool: {function_name}")
            
            # En práctica, esto sería interactivo
            confirmed = self._ask_confirmation(tool_call)
            
            if not confirmed:
                return {
                    "status": "rejected",
                    "reason": "User did not confirm"
                }
        
        return self._execute(tool_call)
    
    def _ask_confirmation(self, tool_call) -> bool:
        """Pide confirmación al usuario."""
        print(f"⚠️ El agente quiere ejecutar: {tool_call.function.name}")
        print(f"   Argumentos: {tool_call.function.arguments}")
        response = input("¿Confirmar? (s/n): ")
        return response.lower() == "s"
```

---

## Best Practices

| Práctica | Descripción |
|----------|-------------|
| **Descripciones claras** | Ayudan al LLM a elegir el tool correcto |
| **Validar inputs** | Nunca confiar en los argumentos del LLM |
| **Manejar errores** | Retornar errores descriptivos |
| **Limitar permisos** | Principio de menor privilegio |
| **Logging** | Registrar todas las ejecuciones |
| **Timeouts** | Evitar tools que bloquean indefinidamente |

---

## Conceptos Relacionados

- [[ReAct Pattern]] - Agentes con tools
- [[MCP - Model Context Protocol]] - Protocolo estándar de tools
- [[Multi-Agent Systems]] - Agentes compartiendo tools
- [[Prompt Engineering]] - Describir tools efectivamente
- [[AI Concepts]] - Índice principal

---

*"Tools are the hands of the AI mind."*
