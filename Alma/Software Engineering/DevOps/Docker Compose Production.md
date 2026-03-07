# Docker Compose Production 🐳

> Docker Compose para desarrollo y producción.

---

## Compose para Desarrollo

```yaml
# docker-compose.yml
services:
  web:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - .:/app
    environment:
      - DEBUG=True
      - DATABASE_URL=postgresql://user:pass@db:5432/myapp
    depends_on:
      db:
        condition: service_healthy
    
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d myapp"]
      interval: 5s
      timeout: 3s
      retries: 5
    
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

---

## Compose para Producción

```yaml
# docker-compose.prod.yml
services:
  web:
    image: myregistry/myapp:${VERSION:-latest}
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
    restart: always
    environment:
      - DATABASE_URL=${DATABASE_URL}
    
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certs:/etc/nginx/certs:ro
```

---

## Comandos

```bash
docker compose up -d
docker compose logs -f web
docker compose exec web bash
docker compose down -v   # Con volumes
docker compose -f docker-compose.prod.yml up -d
```

---

## Conceptos Relacionados

- [[Docker Multi-Stage Builds]] - Multi-stage
- [[Kubernetes Deployments]] - K8s
- [[Nginx Configuration]] - Nginx

---

*"Compose: multi-container Docker made simple."*
