# 04 - Deployment

## Llevando a Producción

Opciones para deployar agentes LangGraph.

## Docker

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```txt
# requirements.txt
langgraph>=0.0.50
langchain-openai>=0.0.5
fastapi>=0.109.0
uvicorn>=0.27.0
python-dotenv>=1.0.0
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  agent:
    build: .
    ports:
      - "8000:8000"
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    volumes:
      - ./checkpoints:/app/checkpoints
    restart: unless-stopped
  
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

volumes:
  redis-data:
```

## Estructura de Proyecto Producción

```
my-langgraph-agent/
├── app/
│   ├── __init__.py
│   ├── main.py           # FastAPI app
│   ├── graphs/
│   │   ├── __init__.py
│   │   └── agent.py      # Definición del grafo
│   ├── nodes/
│   │   ├── __init__.py
│   │   └── processors.py # Nodos
│   ├── tools/
│   │   ├── __init__.py
│   │   └── search.py     # Herramientas
│   └── config.py         # Configuración
├── tests/
│   ├── test_graphs.py
│   └── test_nodes.py
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md
```

## Código de Producción

```python
"""
app/main.py - Entrada principal
"""

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from contextlib import asynccontextmanager
import logging

from app.graphs.agent import create_agent
from app.config import settings

# Logging
logging.basicConfig(level=settings.LOG_LEVEL)
logger = logging.getLogger(__name__)

# Lifecycle
@asynccontextmanager
async def lifespan(app: FastAPI):
    logger.info("🚀 Starting agent service...")
    app.state.agent = create_agent()
    yield
    logger.info("👋 Shutting down...")

# App
app = FastAPI(
    title="LangGraph Agent API",
    version="1.0.0",
    lifespan=lifespan
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.get("/health")
async def health():
    return {"status": "healthy"}
```

```python
"""
app/config.py - Configuración
"""

from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    OPENAI_API_KEY: str
    LOG_LEVEL: str = "INFO"
    ALLOWED_ORIGINS: list[str] = ["*"]
    CHECKPOINT_DB: str = "sqlite:///checkpoints.db"
    
    class Config:
        env_file = ".env"

settings = Settings()
```

## Despliegue Cloud

### Railway / Render
```bash
# Configurar en el dashboard
# Build Command: pip install -r requirements.txt
# Start Command: uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

### AWS Lambda con Mangum
```python
from mangum import Mangum
from app.main import app

handler = Mangum(app)
```

## Checklist de Producción

- [ ] Variables de entorno seguras
- [ ] Logging estructurado
- [ ] Health checks
- [ ] Rate limiting
- [ ] Timeouts configurados
- [ ] Retry logic
- [ ] Monitoreo (métricas)
- [ ] Backups de checkpoints
- [ ] CI/CD pipeline

---

[← Anterior](03_logging.md) | [Siguiente: 05 - Best Practices →](05_best_practices.md)
