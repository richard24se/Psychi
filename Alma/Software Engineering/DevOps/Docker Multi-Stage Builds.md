# Docker Multi-Stage Builds 🐳

> Imágenes Docker optimizadas con multi-stage builds.

---

## Multi-Stage Build

```dockerfile
# Stage 1: Build
FROM python:3.12 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --target=/app/deps -r requirements.txt
COPY . .

# Stage 2: Runtime (imagen final pequeña)
FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /app/deps /usr/local/lib/python3.12/site-packages/
COPY --from=builder /app .
EXPOSE 8000
CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:8000", "app:create_app()"]
```

---

## Go Multi-Stage

```dockerfile
FROM golang:1.22 AS builder
WORKDIR /app
COPY go.* ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /server ./cmd/server

FROM gcr.io/distroless/static-debian12
COPY --from=builder /server /server
EXPOSE 8080
CMD ["/server"]
# Imagen final: ~10MB vs ~1GB
```

---

## Optimizaciones

```dockerfile
# 1. Ordenar por frecuencia de cambio (cache layers)
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .

# 2. .dockerignore
# .git, node_modules, __pycache__, .env, venv

# 3. Non-root user
RUN adduser --disabled-password appuser
USER appuser
```

---

## Tamaños

| Base Image | Tamaño |
|-----------|--------|
| `python:3.12` | ~1GB |
| `python:3.12-slim` | ~150MB |
| `python:3.12-alpine` | ~50MB |
| `distroless` | ~20MB |

---

## Conceptos Relacionados

- [[Kubernetes Deployments]] - K8s
- [[Flask Deployment]] - Flask deploy
- [[Docker Compose Production]] - Compose

---

*"Multi-stage: build fat, ship thin."*
