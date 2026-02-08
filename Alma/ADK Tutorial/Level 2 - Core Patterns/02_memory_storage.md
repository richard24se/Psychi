# 02 - Memory Storage

## State vs Memory

| Concepto | Alcance | Uso |
|----------|---------|-----|
| **State** | Una sesión | Datos temporales de la conversación actual |
| **Memory** | Múltiples sesiones | Conocimiento persistente del usuario |

```
Usuario: "Me llamo Juan y me gusta el café"

        ┌───────────────────────────────────────┐
        │              Sesión 1                 │
        │  State: {nombre: "Juan"}              │
        └───────────────────────────────────────┘
                        │
                        ▼ persistir
        ┌───────────────────────────────────────┐
        │              Memory                   │
        │  - Juan prefiere café                 │
        │  - Último pedido: 2024-01-15          │
        └───────────────────────────────────────┘
                        │
                        ▼ recuperar
        ┌───────────────────────────────────────┐
        │              Sesión 2                 │
        │  "Hola Juan, ¿otro café hoy?"         │
        └───────────────────────────────────────┘
```

## Memory en ADK

Memory es un almacén consultable que el agente puede buscar:

```python
from google.adk.memory import InMemoryMemoryService

# Crear servicio de memoria
memory_service = InMemoryMemoryService()

# El runner usa el memory service
runner = Runner(
    agent=root_agent,
    app_name="mi_app",
    session_service=session_service,
    memory_service=memory_service  # Agregar memory
)
```

## Session Service: Persistencia

### InMemorySessionService (Desarrollo)

```python
from google.adk.sessions import InMemorySessionService

# Solo persiste mientras la app corre
session_service = InMemorySessionService()
```

### DatabaseSessionService (Producción)

```python
from google.adk.sessions import DatabaseSessionService

# Persiste en base de datos
session_service = DatabaseSessionService(
    db_url="postgresql://user:pass@localhost/adk_sessions"
)
```

## Integración con Bases de Datos Vectoriales

Para búsquedas semánticas en memory, integra con vector databases:

### Concepto de Embeddings

```
Texto → "Me gusta el café" 
                ↓ embedding model
Vector → [0.23, -0.45, 0.78, ..., 0.12]  (768 dimensiones)
```

### Arquitectura RAG con Memory

```
┌─────────────────────────────────────────────────────────┐
│                      Query                              │
│                "¿Qué le gusta al usuario?"              │
└─────────────────────┬───────────────────────────────────┘
                      ▼
┌─────────────────────────────────────────────────────────┐
│               Embedding Model                           │
│              (text-embedding-004)                       │
└─────────────────────┬───────────────────────────────────┘
                      ▼
┌─────────────────────────────────────────────────────────┐
│              Vector Database                            │
│   (ChromaDB / Pinecone / Vertex AI Vector Search)       │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ [0.23, ...] → "Usuario prefiere café"           │   │
│  │ [0.31, ...] → "Pedido anterior: latte grande"   │   │
│  │ [0.45, ...] → "Horario preferido: mañanas"      │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────┬───────────────────────────────────┘
                      ▼ búsqueda por similitud
┌─────────────────────────────────────────────────────────┐
│              Resultados Relevantes                      │
│   - "Usuario prefiere café" (score: 0.92)               │
│   - "Pedido anterior: latte" (score: 0.85)              │
└─────────────────────────────────────────────────────────┘
```

## Ejemplo: Memory Tool con ChromaDB

```python
# memory_tools.py
"""
Tools para memoria con ChromaDB.
"""
import logging
import chromadb
from google.adk.tools import ToolContext

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Cliente ChromaDB
chroma_client = chromadb.Client()
collection = chroma_client.create_collection("user_memory")


def save_to_memory(info: str, tool_context: ToolContext) -> dict:
    """
    Guarda información importante en la memoria a largo plazo.
    
    Args:
        info: Información a recordar sobre el usuario.
        tool_context: Contexto con acceso al state.
    """
    user_id = tool_context.state.get("user_id", "default")
    doc_id = f"{user_id}_{len(collection.get()['ids'])}"
    
    collection.add(
        documents=[info],
        ids=[doc_id],
        metadatas=[{"user_id": user_id}]
    )
    
    logger.info(f"Guardado en memoria: {info}")
    return {"status": "success", "saved": info}


def search_memory(query: str, tool_context: ToolContext) -> dict:
    """
    Busca información relevante en la memoria.
    
    Args:
        query: Qué buscar en la memoria.
        tool_context: Contexto con acceso al state.
    """
    results = collection.query(
        query_texts=[query],
        n_results=3
    )
    
    memories = results['documents'][0] if results['documents'] else []
    logger.info(f"Encontrados {len(memories)} recuerdos relevantes")
    
    return {
        "status": "success",
        "memories": memories
    }
```

## Chunking: Dividir Documentos Grandes

Para documentos largos, divide en chunks antes de almacenar:

```python
def chunk_text(text: str, chunk_size: int = 500, overlap: int = 50) -> list:
    """
    Divide texto en chunks con overlap.
    
    Args:
        text: Texto a dividir.
        chunk_size: Tamaño máximo de cada chunk.
        overlap: Superposición entre chunks.
    
    Returns:
        list: Lista de chunks.
    """
    chunks = []
    start = 0
    
    while start < len(text):
        end = start + chunk_size
        chunk = text[start:end]
        chunks.append(chunk)
        start = end - overlap
    
    return chunks


# Ejemplo de uso
documento_largo = "..." * 5000  # Documento grande
chunks = chunk_text(documento_largo)

for i, chunk in enumerate(chunks):
    collection.add(
        documents=[chunk],
        ids=[f"doc_chunk_{i}"],
        metadatas=[{"chunk_index": i, "source": "manual.pdf"}]
    )
```

## Patrón RAG Completo

**R**etrieval **A**ugmented **G**eneration:

```python
# rag_agent/agent.py
"""
Agente con RAG para consultar documentación.
"""
from google.adk.agents import Agent
from google.adk.tools import ToolContext
import chromadb

# Setup ChromaDB
client = chromadb.Client()
docs = client.create_collection("documentation")


def search_docs(query: str) -> dict:
    """
    Busca en la documentación información relevante.
    
    Args:
        query: Pregunta o tema a buscar.
    
    Returns:
        dict: Documentos relevantes encontrados.
    """
    results = docs.query(query_texts=[query], n_results=3)
    return {
        "status": "success",
        "context": results['documents'][0]
    }


root_agent = Agent(
    name="rag_assistant",
    model="gemini-2.0-flash",
    instruction="""
    Eres un asistente que responde preguntas usando la documentación.
    
    ## Proceso
    1. Busca información relevante con search_docs
    2. Usa el contexto encontrado para responder
    3. Si no encuentras información, indícalo
    
    ## Reglas
    - Siempre cita la fuente de tu información
    - No inventes datos que no estén en la documentación
    """,
    tools=[search_docs]
)
```

## Próximo Paso

En el siguiente módulo, aprenderás sobre Workflow Agents para orquestación.

---

[← Anterior](01_sessions_y_estado.md) | [Siguiente: 03 - Workflow Agents →](03_workflow_agents.md)
