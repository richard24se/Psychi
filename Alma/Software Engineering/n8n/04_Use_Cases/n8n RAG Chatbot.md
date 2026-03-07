# n8n RAG Chatbot 🤖

> Caso de uso: Chatbot inteligente que responde usando tu documentación privada.

---

## Arquitectura

```mermaid
sequenceDiagram
    participant User
    participant Webhook
    participant VectorDB
    participant AI
    
    User->>Webhook: Question
    Webhook->>VectorDB: Query Embeddings
    VectorDB-->>Webhook: Relevant Chunks
    Webhook->>AI: Agent (Question + Context)
    AI-->>Webhook: Answer
    Webhook-->>User: Response
```

## Nodos Clave

1. **Webhook (Chat Interface):** Recibe el mensaje del frontend.
2. **Embeddings (OpenAI):** Convierte la pregunta en vector.
3. **Vector Store (Pinecone/Qdrant):** Busca los top-3 chunks más similares.
4. **AI Agent (Chain):** Construye el prompt con contexto.
   - *System:* "Eres un experto en soporte. Responde usando SOLO el contexto."
   - *User:* Pregunta original.
   - *Context:* Chunks recuperados.
5. **Respond to Webhook:** Devuelve el texto generado.

---

## Ingest Pipeline (Previo)

Necesitas un workflow separado para cargar los datos:

1. **File Trigger (o Schedule):** Detecta nuevos PDFs/MDs.
2. **Text Splitter:** Divide en chunks de 1000 tokens.
3. **Embeddings:** Vectoriza cada chunk.
4. **Vector Store (Upsert):** Guarda en la base de datos vectorial.

---

## Conceptos Relacionados

- [[n8n AI Nodes]] - Configuración de vectores
- [[n8n Webhook Patterns]] - Response modes
- [[Internal: RAG Architecture]] - Teoría RAG
