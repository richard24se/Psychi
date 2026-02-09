# GCP Cloud Run ☁️

> Contenedores serverless en Google Cloud.

---

## Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
```

---

## FastAPI App

```python
# main.py
from fastapi import FastAPI
import os

app = FastAPI()


@app.get("/")
def root():
    return {"service": "cloud-run", "version": "1.0"}


@app.get("/health")
def health():
    return {"status": "healthy"}
```

---

## Deploy

```bash
# Build y push
gcloud builds submit --tag gcr.io/PROJECT_ID/my-service

# Deploy
gcloud run deploy my-service \
    --image gcr.io/PROJECT_ID/my-service \
    --platform managed \
    --region us-central1 \
    --allow-unauthenticated \
    --memory 512Mi \
    --cpu 1 \
    --min-instances 0 \
    --max-instances 10
```

---

## Variables de Entorno

```bash
gcloud run services update my-service \
    --set-env-vars DATABASE_URL=postgres://...,API_KEY=xxx
```

---

## Conceptos Relacionados

- [[GCP Overview]] - Servicios GCP
- [[AWS Lambda]] - Alternativa AWS
- [[Docker Containerization]] - Contenedores
- [[Software Engineering]] - Índice

---

*"Containers without the Kubernetes complexity."*
