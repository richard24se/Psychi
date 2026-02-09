# Docker Multi-Stage Builds 🏗️

> Optimizar imágenes Docker.

---

## Problema

```dockerfile
# Sin multi-stage: imagen grande
FROM python:3.11

WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt

# Incluye todo: build tools, cache, etc.
# Resultado: ~1GB+
```

---

## Con Multi-Stage

```dockerfile
# Stage 1: Builder
FROM python:3.11 AS builder

WORKDIR /app

# Instalar dependencias en virtual env
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt


# Stage 2: Runtime (imagen final)
FROM python:3.11-slim

WORKDIR /app

# Copiar solo el venv
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Copiar código
COPY ./src ./src

# Usuario no-root
RUN useradd -m appuser
USER appuser

CMD ["python", "-m", "src.main"]
# Resultado: ~200MB
```

---

## Con uv (Más Rápido)

```dockerfile
FROM ghcr.io/astral-sh/uv:python3.11-bookworm-slim AS builder

WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev


FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /app/.venv /app/.venv
ENV PATH="/app/.venv/bin:$PATH"
COPY ./src ./src
CMD ["python", "-m", "src.main"]
```

---

## Comparison

| Standard | Multi-Stage |
|----------|-------------|
| ~1GB | ~200MB |
| Build tools included | Only runtime |
| Slower pulls | Fast deploys |

---

## Conceptos Relacionados

- [[Docker Containerization]] - Docker
- [[Kubernetes Basics]] - K8s
- [[CI-CD Pipelines]] - CI/CD
- [[Software Engineering]] - Índice

---

*"Smaller images, faster deploys."*
