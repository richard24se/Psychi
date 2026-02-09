# Docker y Containerización 🐳

> Containerización para desarrollo y producción.

---

## Contenido

1. [Dockerfile](#dockerfile)
2. [Docker Compose](#docker-compose)
3. [Multi-stage Builds](#multi-stage-builds)
4. [Best Practices](#best-practices)

---

## Dockerfile

### Python FastAPI

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

# Dependencias del sistema
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Dependencias Python
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Código
COPY . .

# Puerto
EXPOSE 8000

# Comando
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql+asyncpg://postgres:postgres@db/app
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    volumes:
      - .:/app  # Hot reload en desarrollo
    command: uvicorn main:app --reload --host 0.0.0.0
  
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
  
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

---

## Multi-stage Builds

```dockerfile
# Dockerfile.prod
# Etapa 1: Build
FROM python:3.11-slim as builder

WORKDIR /app
COPY requirements.txt .

RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt


# Etapa 2: Producción
FROM python:3.11-slim

WORKDIR /app

# Copiar wheels precompilados
COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir --find-links /wheels -r requirements.txt \
    && rm -rf /wheels

# Copiar solo código necesario
COPY src/ ./src/
COPY main.py .

# Usuario no-root
RUN useradd -m appuser
USER appuser

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--workers", "4"]
```

---

## Best Practices

| Practice | Descripción |
|----------|-------------|
| **Imágenes slim** | Usar python:slim o alpine |
| **Multi-stage** | Separar build de runtime |
| **Non-root user** | Seguridad en producción |
| **Health checks** | HEALTHCHECK en Dockerfile |
| **.dockerignore** | Excluir archivos innecesarios |
| **Layer caching** | Copiar requirements primero |

### .dockerignore

```
__pycache__
*.pyc
.git
.env
.venv
*.md
tests/
```

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - API containerizada
- [[CI-CD Pipelines]] - Deploy automático
- [[Kubernetes Basics]] - Orquestación
- [[Software Engineering]] - Índice principal

---

*"Build once, run anywhere."*
