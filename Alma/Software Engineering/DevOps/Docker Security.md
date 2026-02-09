# Docker Security 🔒

> Buenas prácticas de seguridad en Docker.

---

## Non-Root User

```dockerfile
FROM python:3.11-slim

# Crear usuario
RUN useradd -m -u 1000 appuser

WORKDIR /app
COPY --chown=appuser:appuser . .

# Cambiar a usuario no-root
USER appuser

CMD ["python", "main.py"]
```

---

## Read-Only Filesystem

```yaml
# docker-compose.yml
services:
  api:
    image: my-api
    read_only: true
    tmpfs:
      - /tmp
    volumes:
      - type: tmpfs
        target: /app/cache
```

---

## Security Scanning

```bash
# Trivy
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image my-image:latest

# Snyk
snyk container test my-image:latest
```

---

## Secrets

```yaml
# docker-compose.yml
services:
  api:
    image: my-api
    secrets:
      - db_password
    environment:
      - DB_PASSWORD_FILE=/run/secrets/db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

---

## Best Practices

```dockerfile
# ✅ Minimal base image
FROM python:3.11-alpine

# ✅ Pin versions
RUN pip install fastapi==0.104.0

# ✅ No secrets in layers
# ❌ ENV API_KEY=secret
# ✅ Use runtime secrets

# ✅ Healthcheck
HEALTHCHECK CMD curl -f http://localhost/health || exit 1
```

---

## Conceptos Relacionados

- [[Docker Containerization]] - Docker
- [[Docker Multi-Stage Builds]] - Optimization
- [[OWASP Top 10]] - Security
- [[Software Engineering]] - Índice

---

*"Secure by default."*
