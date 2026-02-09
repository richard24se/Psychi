# Environment Variables 🌍

> Manejar variables de entorno de forma segura.

---

## python-dotenv

```bash
pip install python-dotenv
```

```python
from dotenv import load_dotenv
import os


# Cargar .env
load_dotenv()

# Acceder
database_url = os.getenv("DATABASE_URL")
api_key = os.environ["API_KEY"]  # Raises if missing


# Con default
debug = os.getenv("DEBUG", "false").lower() == "true"
```

---

## .env.example

```bash
# .env.example - Commitear al repo
DATABASE_URL=postgresql://user:password@localhost:5432/db
API_KEY=your-api-key-here
REDIS_URL=redis://localhost:6379
DEBUG=false
SECRET_KEY=generate-a-secure-key
```

---

## Docker

```yaml
# docker-compose.yml
services:
  api:
    image: my-api
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/app
      - DEBUG=false
    env_file:
      - .env.production
```

---

## Secrets en CI/CD

```yaml
# GitHub Actions
jobs:
  deploy:
    steps:
      - name: Deploy
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          API_KEY: ${{ secrets.API_KEY }}
        run: ./deploy.sh
```

---

## Best Practices

- Nunca commitear `.env`
- Usar `.env.example` como template
- Diferentes archivos por environment
- Secrets en vault/secrets manager

---

## Conceptos Relacionados

- [[Config Management]] - Pydantic
- [[Docker Containerization]] - Docker env
- [[HashiCorp Vault]] - Secrets
- [[Software Engineering]] - Índice

---

*"Never hardcode secrets."*
