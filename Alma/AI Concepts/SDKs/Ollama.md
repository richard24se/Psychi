# Ollama 🦙

> LLMs locales sin dependencias cloud.

---

## Instalación

```bash
# MacOS/Linux
curl -fsSL https://ollama.ai/install.sh | sh

# Windows
# Descargar de https://ollama.ai

ollama pull llama3.1
ollama pull codellama
ollama run llama3.1
```

---

## Python Client

```python
import ollama


# Chat simple
response = ollama.chat(
    model='llama3.1',
    messages=[
        {'role': 'user', 'content': 'Explain Python decorators'}
    ]
)
print(response['message']['content'])


# Streaming
for chunk in ollama.chat(
    model='llama3.1',
    messages=[{'role': 'user', 'content': 'Hello'}],
    stream=True
):
    print(chunk['message']['content'], end='')
```

---

## Embeddings

```python
# Generar embeddings localmente
response = ollama.embeddings(
    model='nomic-embed-text',
    prompt='The quick brown fox'
)

embedding = response['embedding']  # Vector de dimensión 768
```

---

## Con LangChain

```python
from langchain_community.llms import Ollama
from langchain_community.embeddings import OllamaEmbeddings


llm = Ollama(model="llama3.1")
embeddings = OllamaEmbeddings(model="nomic-embed-text")

response = llm.invoke("Hello, how are you?")
```

---

## Custom Models

```dockerfile
# Modelfile
FROM llama3.1
PARAMETER temperature 0.7
SYSTEM "You are a helpful coding assistant"
```

```bash
ollama create my-coder -f Modelfile
```

---

## Conceptos Relacionados

- [[LiteLLM]] - Unified API
- [[OpenAI SDK]] - Cloud alternative
- [[Embeddings Deep Dive]] - Embeddings
- [[AI Concepts]] - Índice

---

*"Run LLMs locally, privately."*
