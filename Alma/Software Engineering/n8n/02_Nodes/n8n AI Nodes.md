# n8n AI Nodes 🤖

> Nodos avanzados para integrar LLMs y cadenas de LangChain nativamente.

---

## AI Ecosystem en n8n

n8n integra conceptos de LangChain directamente en el canvas.

```mermaid
graph TD
    Agent[AI Agent Node]
    
    Agent --> Model[Chat Model]
    Agent --> Tools[Tools]
    Agent --> Memory[Memory]
    Agent --> Output[Output Parser]
    
    Model -.-> OpenAI[OpenAI / GPT-4]
    Model -.-> Anthropic[Anthropic / Claude]
    Model -.-> Ollama[Ollama / Local Llama3]
    
    Tools -.-> Calculator
    Tools -.-> Wikipedia
    Tools -.-> CustomTool[Custom Workflow Tool]
    
    Memory -.-> Window[Window Buffer]
    Memory -.-> Redis[Redis Chat Memory]
```

---

## AI Agent Node

El cerebro de la operación. Puede ejecutar herramientas autónomamente.

- **System Message:** Prompt inicial (Personalidad, reglas).
- **Tools:** Habilita capacidades (Google Search, Calculator, HTTP Request).
- **Mechanism:** ReAct, OpenAI Functions, o Chain.

### Ejemplo de Configuración
1. **Model:** OpenAI Chat Model (GPT-4o).
2. **System Prompt:** "Eres un analista financiero. Usa las herramientas para buscar precios de acciones."
3. **Tools:** 
   - *HTTP Request Tool:* Conectado a AlphaVantage API.
   - *Calculator Tool:* Para porcentajes.
4. **Memory:** Window Buffer Memory (recuerda los últimos 10 mensajes).

---

## Vector Store Nodes

Para RAG (Retrieval Augmented Generation).

1. **Embeddings:** Convierte texto a vectores (OpenAI Embedding).
2. **Vector Store:** Guarda vectores (Pinecone, Qdrant, Supabase).
3. **Retriever:** Busca vectores similares a la pregunta del usuario.

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant VectorDB

    User->>Agent: "How do I reset my password?"
    Agent->>VectorDB: Search("reset password")
    VectorDB-->>Agent: Returns relevant docs chunks
    Agent->>Agent: Generate Answer(Query + Docs)
    Agent-->>User: "You can reset it at settings..."
```

---

## Conceptos Relacionados

- [[n8n RAG Chatbot]] - Caso de uso completo
- [[MCP Protocol]] - Protocolo soportado vía herramientas custom
- [[Internal: AI Concepts]] - Teoría general de AI
