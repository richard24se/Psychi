# Guía de Conceptos AI/ML 🧠

> RAG, Embeddings, Vector Databases y Protocolos de Agentes — Overview y links a artículos detallados.

---

## Contenido

| Tema | Artículo Detallado |
|------|-------------------|
| RAG | [[RAG - Retrieval Augmented Generation]] |
| Chunking | [[Chunking Strategies]] |
| Embeddings | [[Embeddings Deep Dive]] |
| Vector DBs | [[Vector Databases]] |
| MCP | [[MCP Protocol]] · [[MCP - Zero to Hero Guide]] |
| A2A | [[A2A Protocol]] |

---

## RAG en 1 Minuto

```
Documents → Chunking → Embedding → Vector DB (indexación)
Query → Embedding → Search → Top-K Chunks → LLM → Respuesta
```

> El LLM responde usando **tus datos**, no solo su entrenamiento.

→ Ver detalles: [[RAG - Retrieval Augmented Generation]]

---

## Chunking en 1 Minuto

| Estrategia | Uso |
|------------|-----|
| Fixed Size | Simple, rápido |
| Sentence | Textos naturales |
| Recursive | Más flexible (LangChain) |
| Semantic | Mejor precisión |

→ Ver detalles: [[Chunking Strategies]]

---

## Embeddings en 1 Minuto

```
"gato"   → [0.23, -0.45, 0.78, ...]  (768 dims)
"felino" → [0.25, -0.42, 0.76, ...]  (similar!)
"carro"  → [0.89, 0.12, -0.34, ...]  (diferente)
```

| Modelo | Dims | Tipo |
|--------|------|------|
| text-embedding-3-small | 1536 | OpenAI |
| all-MiniLM-L6-v2 | 384 | Open source |
| text-embedding-004 | 768 | Google |

→ Ver detalles: [[Embeddings Deep Dive]]

---

## Vector Databases en 1 Minuto

| DB | Tipo | Característica |
|----|------|---------------|
| ChromaDB | Local | Dev-friendly |
| Pinecone | Cloud | Serverless |
| pgvector | PostgreSQL | SQL + vectores |
| Qdrant | Open source | Rust, rápido |

→ Ver detalles: [[Vector Databases]]

---

## MCP en 1 Minuto

```
Agent → MCP Client → MCP Server → Tools/Resources/Prompts
```

**MCP = USB para LLMs** — un protocolo estándar para conectar cualquier LLM con cualquier herramienta.

→ Ver detalles: [[MCP Protocol]] · [[MCP - Zero to Hero Guide]]

---

## A2A en 1 Minuto

```
Agent A (GCP) ←── A2A Protocol (HTTP) ──→ Agent B (AWS)
```

**A2A = Agent to Agent** — protocolo de Google para comunicación inter-agentes.

| MCP | A2A |
|-----|-----|
| Agent ↔ Tools/Data | Agent ↔ Agent |
| Anthropic | Google |

→ Ver detalles: [[A2A Protocol]]

---

## Conceptos Relacionados

- [[AI Concepts]] - Índice completo de AI
- [[LangChain Framework]] - Framework de AI
- [[AI Agents and Multi-Agent Systems]] - Agentes
- [[RAG Architecture]] - RAG en producción

---

## Recursos

- [OpenAI Embeddings Guide](https://platform.openai.com/docs/guides/embeddings)
- [Sentence Transformers](https://www.sbert.net/)
- [ChromaDB Documentation](https://docs.trychroma.com/)
- [MCP Specification](https://spec.modelcontextprotocol.io/)

---

*"El conocimiento aumentado es conocimiento potenciado."*
