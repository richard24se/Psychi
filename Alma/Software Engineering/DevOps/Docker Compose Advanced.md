# Docker Compose Advanced 🐳

> Orquestación local de múltiples contenedores.

---

## Stack Desarrollo Completo

```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
      target: development
    ports:
      - "8000:8000"
    volumes:
      - .:/app
      - /app/.venv  # Excluir venv del volumen
    environment:
      - DATABASE_URL=postgresql+asyncpg://postgres:postgres@db/app
      - REDIS_URL=redis://redis:6379
      - DEBUG=true
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    command: uvicorn main:app --reload --host 0.0.0.0
    networks:
      - app-network

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/init.sql
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - app-network

  celery:
    build: .
    command: celery -A tasks worker --loglevel=info
    volumes:
      - .:/app
    environment:
      - CELERY_BROKER_URL=redis://redis:6379/0
    depends_on:
      - redis
    networks:
      - app-network

  celery-beat:
    build: .
    command: celery -A tasks beat --loglevel=info
    volumes:
      - .:/app
    environment:
      - CELERY_BROKER_URL=redis://redis:6379/0
    depends_on:
      - redis
    networks:
      - app-network

volumes:
  postgres_data:
  redis_data:

networks:
  app-network:
    driver: bridge
```

---

## Override para Desarrollo

```yaml
# docker-compose.override.yml
version: '3.8'

services:
  api:
    build:
      target: development
    volumes:
      - .:/app
    environment:
      - DEBUG=true
    
  # Herramientas de desarrollo
  adminer:
    image: adminer
    ports:
      - "8080:8080"
    networks:
      - app-network
```

---

## Producción

```yaml
# docker-compose.prod.yml
version: '3.8'

services:
  api:
    build:
      target: production
    restart: always
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
    environment:
      - DEBUG=false
    
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./certs:/etc/nginx/certs
    depends_on:
      - api
```

---

## Comandos

```bash
# Desarrollo
docker compose up -d
docker compose logs -f api
docker compose exec api bash

# Producción
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

# Reconstruir
docker compose build --no-cache

# Limpiar
docker compose down -v  # Incluye volúmenes
```

---

## Healthchecks

```yaml
services:
  api:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

---

## Conceptos Relacionados

- [[Docker Containerization]] - Docker básico
- [[Kubernetes Basics]] - Producción
- [[CI-CD Pipelines]] - Integración
- [[Software Engineering]] - Índice principal

---

*"Compose: Multi-container applications made simple."*
