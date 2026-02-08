# Guía de Conceptos AI/ML 🧠

RAG, Embeddings, Vector Databases y Protocolos de Agentes.

---

## Contenido

1. [RAG - Retrieval Augmented Generation](#rag---retrieval-augmented-generation)
2. [Chunking](#chunking)
3. [Embeddings](#embeddings)
4. [Vector Databases](#vector-databases)
5. [MCP - Model Context Protocol](#mcp---model-context-protocol)
6. [A2A - Agent to Agent Protocol](#a2a---agent-to-agent-protocol)

---

# RAG - Retrieval Augmented Generation

## El Problema

Los LLMs tienen conocimiento limitado:
- **Entrenamiento fijo**: No saben nada después de su fecha de corte
- **Sin datos privados**: No conocen tu documentación interna
- **Alucinaciones**: Inventan información cuando no saben

## La Solución: RAG

**RAG** combina **recuperación de documentos** + **generación del LLM**:

```
┌─────────────────────────────────────────────────────────────────┐
│                         RAG Pipeline                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. INDEXACIÓN (offline)                                         │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌──────────────┐  │
│  │Documents│ →  │Chunking │ →  │Embedding│ →  │Vector Database│ │
│  │  (PDF,  │    │ (split) │    │ (encode)│    │   (store)    │  │
│  │  docs)  │    │         │    │         │    │              │  │
│  └─────────┘    └─────────┘    └─────────┘    └──────────────┘  │
│                                                                  │
│  2. CONSULTA (runtime)                                           │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌──────────────┐  │
│  │  Query  │ →  │Embedding│ →  │ Search  │ →  │   Top-K      │  │
│  │ "¿Cómo  │    │ (encode)│    │(similar)│    │  Relevant    │  │
│  │  ...?"  │    │         │    │         │    │   Chunks     │  │
│  └─────────┘    └─────────┘    └─────────┘    └──────┬───────┘  │
│                                                       │          │
│  3. GENERACIÓN                                        ▼          │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  LLM recibe: Query + Contexto relevante → Genera respuesta  │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Implementación Básica

```python
# rag/pipeline.py
"""Pipeline RAG básico."""
import logging
from typing import List
from sentence_transformers import SentenceTransformer
import chromadb
from openai import OpenAI

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


class RAGPipeline:
    """
    Pipeline RAG para consultar documentos.
    
    Attributes:
        embedder: Modelo para crear embeddings.
        collection: Colección de vectores.
        llm: Cliente del LLM.
    """
    
    def __init__(self):
        # Modelo de embeddings
        self.embedder = SentenceTransformer('all-MiniLM-L6-v2')
        
        # Vector database
        self.chroma = chromadb.Client()
        self.collection = self.chroma.create_collection("documents")
        
        # LLM
        self.llm = OpenAI()
        
        logger.info("RAG Pipeline initialized")
    
    def add_documents(self, documents: List[str], ids: List[str]):
        """
        Indexa documentos en la base vectorial.
        
        Args:
            documents: Lista de textos.
            ids: IDs únicos para cada documento.
        """
        # Crear embeddings
        embeddings = self.embedder.encode(documents).tolist()
        
        # Almacenar en ChromaDB
        self.collection.add(
            documents=documents,
            embeddings=embeddings,
            ids=ids
        )
        
        logger.info(f"Indexed {len(documents)} documents")
    
    def query(self, question: str, top_k: int = 3) -> str:
        """
        Consulta RAG: busca contexto y genera respuesta.
        
        Args:
            question: Pregunta del usuario.
            top_k: Número de documentos a recuperar.
        
        Returns:
            str: Respuesta generada.
        """
        # 1. Crear embedding de la pregunta
        query_embedding = self.embedder.encode([question]).tolist()
        
        # 2. Buscar documentos similares
        results = self.collection.query(
            query_embeddings=query_embedding,
            n_results=top_k
        )
        
        context = "\n\n".join(results['documents'][0])
        logger.info(f"Retrieved {len(results['documents'][0])} chunks")
        
        # 3. Generar respuesta con LLM
        response = self.llm.chat.completions.create(
            model="gpt-4o-mini",
            messages=[
                {
                    "role": "system",
                    "content": """Responde usando SOLO el contexto proporcionado.
                    Si la información no está en el contexto, di "No tengo esa información".
                    Cita las fuentes cuando sea posible."""
                },
                {
                    "role": "user",
                    "content": f"Contexto:\n{context}\n\nPregunta: {question}"
                }
            ]
        )
        
        return response.choices[0].message.content


# Uso
rag = RAGPipeline()

# Indexar documentos
docs = [
    "Python fue creado por Guido van Rossum en 1991.",
    "Python es un lenguaje interpretado de alto nivel.",
    "Django y Flask son frameworks web populares de Python."
]
rag.add_documents(docs, ["doc1", "doc2", "doc3"])

# Consultar
answer = rag.query("¿Quién creó Python?")
print(answer)  # "Python fue creado por Guido van Rossum en 1991."
```

---

# Chunking

## ¿Por qué Chunking?

Los documentos largos no caben en:
- El **límite de tokens** del modelo de embedding
- El **contexto** del LLM

## Estrategias de Chunking

| Estrategia | Descripción | Uso |
|------------|-------------|-----|
| **Fixed Size** | Chunks de N caracteres/tokens | Simple, rápido |
| **Sentence** | Por oraciones | Textos naturales |
| **Paragraph** | Por párrafos | Documentos estructurados |
| **Semantic** | Por significado | Mejor precisión |
| **Recursive** | Divide hasta tamaño ideal | Más flexible |

## Implementaciones

### Fixed Size con Overlap

```python
def chunk_fixed_size(
    text: str,
    chunk_size: int = 500,
    overlap: int = 50
) -> List[str]:
    """
    Divide texto en chunks de tamaño fijo con overlap.
    
    Args:
        text: Texto a dividir.
        chunk_size: Tamaño de cada chunk.
        overlap: Superposición entre chunks.
    
    Returns:
        List[str]: Lista de chunks.
    """
    chunks = []
    start = 0
    
    while start < len(text):
        end = start + chunk_size
        chunk = text[start:end]
        chunks.append(chunk)
        start = end - overlap
    
    return chunks
```

### Por Oraciones

```python
import nltk
nltk.download('punkt')

def chunk_by_sentences(
    text: str,
    max_sentences: int = 5
) -> List[str]:
    """
    Divide texto agrupando oraciones.
    
    Args:
        text: Texto a dividir.
        max_sentences: Oraciones por chunk.
    
    Returns:
        List[str]: Lista de chunks.
    """
    sentences = nltk.sent_tokenize(text)
    chunks = []
    
    for i in range(0, len(sentences), max_sentences):
        chunk = " ".join(sentences[i:i + max_sentences])
        chunks.append(chunk)
    
    return chunks
```

### Recursive (LangChain style)

```python
def chunk_recursive(
    text: str,
    chunk_size: int = 500,
    separators: List[str] = ["\n\n", "\n", ". ", " "]
) -> List[str]:
    """
    Divide recursivamente usando múltiples separadores.
    
    Args:
        text: Texto a dividir.
        chunk_size: Tamaño máximo de chunk.
        separators: Lista de separadores en orden de preferencia.
    
    Returns:
        List[str]: Lista de chunks.
    """
    if len(text) <= chunk_size:
        return [text]
    
    chunks = []
    
    for separator in separators:
        if separator in text:
            parts = text.split(separator)
            current_chunk = ""
            
            for part in parts:
                if len(current_chunk) + len(part) <= chunk_size:
                    current_chunk += part + separator
                else:
                    if current_chunk:
                        chunks.append(current_chunk.strip())
                    current_chunk = part + separator
            
            if current_chunk:
                chunks.append(current_chunk.strip())
            
            return chunks
    
    # Fallback: fixed size
    return chunk_fixed_size(text, chunk_size)
```

### Semantic Chunking

```python
from sentence_transformers import SentenceTransformer
import numpy as np

def chunk_semantic(
    text: str,
    similarity_threshold: float = 0.5
) -> List[str]:
    """
    Divide por similitud semántica entre oraciones.
    
    Args:
        text: Texto a dividir.
        similarity_threshold: Umbral de similitud.
    
    Returns:
        List[str]: Lista de chunks semánticos.
    """
    model = SentenceTransformer('all-MiniLM-L6-v2')
    sentences = nltk.sent_tokenize(text)
    embeddings = model.encode(sentences)
    
    chunks = []
    current_chunk = [sentences[0]]
    
    for i in range(1, len(sentences)):
        # Calcular similitud coseno
        sim = np.dot(embeddings[i], embeddings[i-1]) / (
            np.linalg.norm(embeddings[i]) * np.linalg.norm(embeddings[i-1])
        )
        
        if sim >= similarity_threshold:
            current_chunk.append(sentences[i])
        else:
            chunks.append(" ".join(current_chunk))
            current_chunk = [sentences[i]]
    
    if current_chunk:
        chunks.append(" ".join(current_chunk))
    
    return chunks
```

---

# Embeddings

## ¿Qué son los Embeddings?

**Embeddings** son representaciones numéricas (vectores) del texto que capturan su significado semántico:

```
"gato" → [0.23, -0.45, 0.78, ..., 0.12]  (768 dims)
"felino" → [0.25, -0.42, 0.76, ..., 0.14]  (similar!)
"carro" → [0.89, 0.12, -0.34, ..., 0.67]  (diferente)
```

## Modelos de Embedding

| Modelo | Dimensiones | Uso |
|--------|-------------|-----|
| **text-embedding-3-small** | 1536 | OpenAI, general |
| **text-embedding-3-large** | 3072 | OpenAI, alta precisión |
| **all-MiniLM-L6-v2** | 384 | Open source, rápido |
| **all-mpnet-base-v2** | 768 | Open source, preciso |
| **text-embedding-004** | 768 | Google, general |

## Crear Embeddings

### Con OpenAI

```python
from openai import OpenAI

client = OpenAI()

def get_embedding_openai(text: str) -> List[float]:
    """
    Crea embedding usando OpenAI.
    
    Args:
        text: Texto a convertir.
    
    Returns:
        List[float]: Vector de embedding.
    """
    response = client.embeddings.create(
        model="text-embedding-3-small",
        input=text
    )
    return response.data[0].embedding
```

### Con Sentence Transformers (Open Source)

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer('all-MiniLM-L6-v2')

def get_embedding_local(text: str) -> List[float]:
    """
    Crea embedding usando modelo local.
    
    Args:
        text: Texto a convertir.
    
    Returns:
        List[float]: Vector de embedding.
    """
    return model.encode(text).tolist()
```

### Con Google

```python
import google.generativeai as genai

def get_embedding_google(text: str) -> List[float]:
    """
    Crea embedding usando Google.
    
    Args:
        text: Texto a convertir.
    
    Returns:
        List[float]: Vector de embedding.
    """
    result = genai.embed_content(
        model="models/text-embedding-004",
        content=text
    )
    return result['embedding']
```

## Similitud entre Embeddings

```python
import numpy as np

def cosine_similarity(vec1: List[float], vec2: List[float]) -> float:
    """
    Calcula similitud coseno entre dos vectores.
    
    Args:
        vec1: Primer vector.
        vec2: Segundo vector.
    
    Returns:
        float: Similitud entre -1 y 1.
    """
    v1, v2 = np.array(vec1), np.array(vec2)
    return np.dot(v1, v2) / (np.linalg.norm(v1) * np.linalg.norm(v2))


# Ejemplo
emb_gato = get_embedding_local("gato")
emb_felino = get_embedding_local("felino")
emb_carro = get_embedding_local("automóvil")

print(cosine_similarity(emb_gato, emb_felino))  # ~0.85 (muy similar)
print(cosine_similarity(emb_gato, emb_carro))   # ~0.20 (diferente)
```

---

# Vector Databases

## ¿Qué son?

Bases de datos optimizadas para almacenar y buscar **vectores de alta dimensión**.

## Opciones Populares

| Base de Datos | Tipo | Características |
|---------------|------|-----------------|
| **ChromaDB** | In-memory/local | Simple, dev-friendly |
| **Pinecone** | Managed cloud | Escalable, serverless |
| **Weaviate** | Open source | Full-text + vector |
| **Qdrant** | Open source | Rust, muy rápido |
| **Milvus** | Open source | Enterprise, scalable |
| **pgvector** | PostgreSQL ext | SQL + vectores |

## ChromaDB (Local/Dev)

```python
import chromadb

# Crear cliente
client = chromadb.Client()  # In-memory
# client = chromadb.PersistentClient("./chroma_data")  # Persistente

# Crear colección
collection = client.create_collection(
    name="my_docs",
    metadata={"hnsw:space": "cosine"}
)

# Agregar documentos
collection.add(
    documents=["Python es genial", "JavaScript es popular"],
    metadatas=[{"source": "docs"}, {"source": "web"}],
    ids=["doc1", "doc2"]
)

# Buscar
results = collection.query(
    query_texts=["lenguajes de programación"],
    n_results=2
)
print(results['documents'])
```

## Pinecone (Cloud)

```python
from pinecone import Pinecone

# Inicializar
pc = Pinecone(api_key="your-api-key")
index = pc.Index("my-index")

# Upsert vectores
index.upsert(
    vectors=[
        {
            "id": "doc1",
            "values": [0.1, 0.2, ...],  # 1536 dims
            "metadata": {"text": "Python es genial"}
        }
    ]
)

# Buscar
results = index.query(
    vector=[0.1, 0.2, ...],
    top_k=5,
    include_metadata=True
)
```

## pgvector (PostgreSQL)

```sql
-- Habilitar extensión
CREATE EXTENSION vector;

-- Crear tabla con columna vector
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding vector(768)
);

-- Insertar
INSERT INTO documents (content, embedding)
VALUES ('Python es genial', '[0.1, 0.2, ...]');

-- Buscar por similitud (coseno)
SELECT content, 1 - (embedding <=> '[0.1, 0.2, ...]') AS similarity
FROM documents
ORDER BY embedding <=> '[0.1, 0.2, ...]'
LIMIT 5;
```

---

# MCP - Model Context Protocol

## ¿Qué es MCP?

**Model Context Protocol** es un estándar abierto (de Anthropic) para conectar agentes con servicios externos.

```
┌─────────────────────────────────────────────────────────────┐
│                    Antes de MCP                              │
│                                                              │
│  Agent ──► Custom API 1 (Google Drive)                       │
│        ──► Custom API 2 (Slack)                              │
│        ──► Custom API 3 (Database)                           │
│        ──► ... (N integraciones custom)                      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     Con MCP                                  │
│                                                              │
│  Agent ──► MCP Protocol ──► Cualquier MCP Server            │
│                              (estandarizado)                 │
└─────────────────────────────────────────────────────────────┘
```

## Componentes MCP

| Componente | Descripción |
|------------|-------------|
| **Client** | El agente que consume servicios |
| **Server** | Proveedor que expone recursos/tools |
| **Resources** | Datos estáticos (documentos, configs) |
| **Tools** | Acciones ejecutables |
| **Prompts** | Templates reutilizables |

## Ejemplo: MCP Server

```python
# mcp_server.py
"""Servidor MCP simple."""
from mcp.server import Server
from mcp.types import Tool, Resource


server = Server("my-server")


@server.tool()
def search_database(query: str) -> dict:
    """
    Busca en la base de datos.
    
    Args:
        query: Término de búsqueda.
    
    Returns:
        dict: Resultados encontrados.
    """
    # Implementación
    results = db.search(query)
    return {"results": results}


@server.resource("config://app")
def get_config() -> str:
    """Retorna configuración de la app."""
    return json.dumps({"version": "1.0", "env": "prod"})


# Correr servidor
if __name__ == "__main__":
    server.run()
```

## MCP Client

```python
# mcp_client.py
"""Cliente MCP."""
from mcp.client import Client


async def use_mcp_server():
    """Usa un servidor MCP."""
    async with Client("http://localhost:3000") as client:
        # Listar tools disponibles
        tools = await client.list_tools()
        print(f"Tools: {[t.name for t in tools]}")
        
        # Llamar tool
        result = await client.call_tool(
            "search_database",
            arguments={"query": "python"}
        )
        print(f"Results: {result}")
        
        # Leer resource
        config = await client.read_resource("config://app")
        print(f"Config: {config}")
```

## Servidores MCP Populares

| Servidor | Uso |
|----------|-----|
| `@modelcontextprotocol/server-memory` | Memoria persistente |
| `@modelcontextprotocol/server-filesystem` | Acceso a archivos |
| `@modelcontextprotocol/server-github` | GitHub API |
| `@modelcontextprotocol/server-slack` | Slack API |
| `@modelcontextprotocol/server-postgres` | PostgreSQL |

---

# A2A - Agent to Agent Protocol

## ¿Qué es A2A?

**Agent-to-Agent** es el protocolo de Google para comunicación entre agentes de diferentes sistemas.

```
┌─────────────────────────────────────────────────────────────┐
│                    Sistema A (GCP)                           │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                 ADK Agent                            │    │
│  └─────────────────────────────────────────────────────┘    │
└───────────────────────────┬─────────────────────────────────┘
                            │ A2A Protocol (HTTP/gRPC)
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Sistema B (AWS)                           │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              LangGraph Agent                         │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

## Casos de Uso

| Caso | Descripción |
|------|-------------|
| **Multi-Cloud** | Agentes en GCP ↔ AWS ↔ Azure |
| **Multi-Framework** | ADK ↔ LangGraph ↔ CrewAI |
| **Microservicios** | Cada servicio con su agente |
| **Federación** | Empresas compartiendo agentes |

## Estructura de Mensaje A2A

```python
# Mensaje A2A conceptual
a2a_message = {
    "task": {
        "id": "task-123",
        "description": "Analiza este documento",
        "context": {
            "document_url": "https://..."
        },
        "constraints": {
            "language": "es",
            "max_tokens": 500
        }
    },
    "sender": {
        "agent_id": "coordinator@company-a.com",
        "capabilities": ["orchestration", "summarization"]
    },
    "recipient": {
        "agent_id": "analyst@company-b.com",
        "required_capabilities": ["document_analysis"]
    },
    "metadata": {
        "priority": "high",
        "deadline": "2024-01-15T12:00:00Z"
    }
}
```

## MCP vs A2A

| Aspecto | MCP | A2A |
|---------|-----|-----|
| **Propósito** | Agent ↔ Tools/Data | Agent ↔ Agent |
| **Modelo** | Cliente-Servidor | Peer-to-peer |
| **Estándar** | Anthropic | Google |
| **Uso** | Integrar APIs, DBs | Sistemas multi-agente |

---

## Recursos Adicionales

- [OpenAI Embeddings Guide](https://platform.openai.com/docs/guides/embeddings)
- [Sentence Transformers](https://www.sbert.net/)
- [ChromaDB Documentation](https://docs.trychroma.com/)
- [MCP Specification](https://spec.modelcontextprotocol.io/)
- [LangChain RAG Tutorial](https://python.langchain.com/docs/tutorials/rag/)

---

*"El conocimiento aumentado es conocimiento potenciado."*
