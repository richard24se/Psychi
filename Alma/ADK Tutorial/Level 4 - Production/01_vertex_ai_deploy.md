# 01 - Vertex AI Deploy

## Opciones de Deployment

| Opción | Descripción | Uso |
|--------|-------------|-----|
| **Local** | `adk run` / `adk web` | Desarrollo |
| **Cloud Run** | Containerizado | APIs escalables |
| **Vertex AI Agent Engine** | Managed runtime | Producción enterprise |

## Vertex AI Agent Engine

El **Agent Engine** es el runtime managed de Google para agentes ADK:

```
┌─────────────────────────────────────────────────────────────┐
│                    Vertex AI                                 │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Agent Engine Runtime                    │    │
│  │  ┌───────────┐  ┌───────────┐  ┌──────────────┐    │    │
│  │  │ Tu Agente │  │ Sessions  │  │ Auto-scaling │    │    │
│  │  │   (ADK)   │  │  Storage  │  │              │    │    │
│  │  └───────────┘  └───────────┘  └──────────────┘    │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Monitoring • Logging • Security • Networking                │
└─────────────────────────────────────────────────────────────┘
```

## Pre-requisitos

1. Proyecto de Google Cloud
2. Vertex AI API habilitada
3. Cuenta de servicio con permisos
4. `gcloud` CLI instalado

```bash
# Login y configuración
gcloud auth login
gcloud config set project mi-proyecto-id

# Habilitar APIs
gcloud services enable aiplatform.googleapis.com
gcloud services enable storage.googleapis.com
```

## Deploy con ADK CLI

### 1. Configurar Proyecto

```bash
# Estructura del proyecto
my_agent/
├── __init__.py
├── agent.py
├── tools.py
└── requirements.txt
```

### 2. Requirements

```text
# requirements.txt
google-adk>=0.1.0
google-cloud-aiplatform>=1.38.0
```

### 3. Deploy

```bash
# Deploy a Agent Engine
adk deploy my_agent \
    --project=mi-proyecto-id \
    --region=us-central1
```

## Deploy Programático

```python
# deploy.py
"""
Script de deployment a Vertex AI.
"""
import logging
from google.cloud import aiplatform
from google.adk.deploy import AgentDeployer

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


def deploy_agent():
    """Despliega el agente a Vertex AI."""
    
    # Inicializar cliente
    aiplatform.init(
        project="mi-proyecto-id",
        location="us-central1"
    )
    
    # Configurar deployer
    deployer = AgentDeployer(
        agent_module="my_agent",
        display_name="Production Agent",
        description="Agente de producción para servicio al cliente"
    )
    
    # Deploy
    endpoint = deployer.deploy(
        machine_type="n1-standard-4",
        min_replicas=1,
        max_replicas=10
    )
    
    logger.info(f"Agente desplegado en: {endpoint.resource_name}")
    return endpoint


if __name__ == "__main__":
    deploy_agent()
```

## Configuración de Recursos

```python
# Configuración de escalado
deployer.deploy(
    machine_type="n1-standard-4",
    min_replicas=1,
    max_replicas=10,
    
    # Auto-scaling
    target_cpu_utilization=70,
    
    # Networking
    enable_private_endpoint=True,
    
    # Security
    service_account="agent-sa@proyecto.iam.gserviceaccount.com"
)
```

## Variables de Entorno en Producción

```python
# Usar Secret Manager para API keys
from google.cloud import secretmanager

def get_secret(secret_name: str) -> str:
    """Obtiene secreto de Secret Manager."""
    client = secretmanager.SecretManagerServiceClient()
    name = f"projects/mi-proyecto/secrets/{secret_name}/versions/latest"
    response = client.access_secret_version(request={"name": name})
    return response.payload.data.decode("UTF-8")

# En el agente
import os
os.environ["GOOGLE_API_KEY"] = get_secret("gemini-api-key")
```

## Cloud Run (Alternativa)

Para más control, puedes containerizar con Cloud Run:

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["adk", "serve", "my_agent", "--host", "0.0.0.0", "--port", "8080"]
```

```bash
# Build y deploy
gcloud builds submit --tag gcr.io/mi-proyecto/my-agent
gcloud run deploy my-agent \
    --image gcr.io/mi-proyecto/my-agent \
    --platform managed \
    --region us-central1 \
    --allow-unauthenticated
```

## Próximo Paso

En el siguiente módulo, aprenderás sobre testing con TDD y BDD.

---

[← README](README.md) | [Siguiente: 02 - Testing TDD/BDD →](02_testing_tdd_bdd.md)
