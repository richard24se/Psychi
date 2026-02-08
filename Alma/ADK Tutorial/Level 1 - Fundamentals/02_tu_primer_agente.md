# 02 - Tu Primer Agente

## Instalación

### 1. Crear Entorno Virtual

```bash
# Crear entorno
python -m venv .venv

# Activar (Linux/macOS)
source .venv/bin/activate

# Activar (Windows PowerShell)
.venv\Scripts\Activate.ps1
```

### 2. Instalar ADK

```bash
pip install google-adk
```

## Estructura del Proyecto

ADK requiere una estructura específica:

```
parent_folder/
├── mi_agente/
│   ├── __init__.py
│   └── agent.py
└── .env
```

> [!IMPORTANT]
> El nombre de la carpeta (`mi_agente`) será el nombre del paquete Python.

## Paso a Paso

### 1. Crear la Estructura

```bash
mkdir mi_agente
```

### 2. Crear `__init__.py`

```python
# mi_agente/__init__.py
from . import agent
```

### 3. Crear `agent.py`

```python
# mi_agente/agent.py
from google.adk.agents import Agent

root_agent = Agent(
    name="mi_primer_agente",
    model="gemini-2.0-flash",
    description="Un agente simple que saluda.",
    instruction="""
    Eres un asistente amigable que saluda a los usuarios.
    Responde siempre en español.
    Sé conciso pero amable.
    """
)
```

> [!NOTE]
> La variable **debe** llamarse `root_agent` para que ADK la detecte automáticamente.

### 4. Configurar API Key

Crea un archivo `.env` en la carpeta padre:

```bash
# .env
GOOGLE_API_KEY=tu-api-key-aqui
```

Para obtener tu API Key:
1. Ve a [Google AI Studio](https://aistudio.google.com/)
2. Crea o selecciona un proyecto
3. Genera una API Key

## Ejecutar el Agente

### Opción 1: Terminal Interactivo

```bash
adk run mi_agente
```

Esto abre un chat en terminal:

```
> Hola!
Agent: ¡Hola! ¿En qué puedo ayudarte hoy?

> ¿Cómo estás?
Agent: ¡Muy bien, gracias por preguntar! ¿Y tú?
```

### Opción 2: Interfaz Web

```bash
adk web mi_agente
```

Abre `http://localhost:8000` en tu navegador para una UI interactiva.

## Código Completo

```python
# mi_agente/agent.py
"""
Mi primer agente con ADK.

Este agente simple demuestra la estructura básica
de un agente ADK.
"""
import logging
from google.adk.agents import Agent

# Configurar logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Definir el agente
root_agent = Agent(
    name="mi_primer_agente",
    model="gemini-2.0-flash",
    description="Un agente simple que saluda a los usuarios.",
    instruction="""
    Eres un asistente amigable que saluda a los usuarios.
    
    Reglas:
    - Responde siempre en español
    - Sé conciso pero amable
    - Si te preguntan algo que no sabes, sé honesto
    """
)

logger.info("Agente 'mi_primer_agente' cargado correctamente")
```

## Estructura de Archivos Final

```
parent_folder/
├── mi_agente/
│   ├── __init__.py      # from . import agent
│   └── agent.py         # root_agent = Agent(...)
├── .env                  # GOOGLE_API_KEY=...
└── .venv/               # Entorno virtual
```

## Troubleshooting

| Error | Solución |
|-------|----------|
| `ModuleNotFoundError: google.adk` | Activar venv y reinstalar: `pip install google-adk` |
| `API key not found` | Verificar `.env` está en la carpeta correcta |
| `root_agent not found` | Variable debe llamarse exactamente `root_agent` |

## Próximo Paso

En el siguiente módulo, exploraremos los LLM Agents en detalle.

---

[← Anterior](01_que_es_adk.md) | [Siguiente: 03 - LLM Agents →](03_llm_agents.md)
