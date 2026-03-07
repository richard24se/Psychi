# Secrets Management 🔐

> Gestión segura de secrets en aplicaciones y CI/CD.

---

## HashiCorp Vault

```bash
# Almacenar secret
vault kv put secret/myapp db_password="super-secret" api_key="sk-12345"

# Leer secret
vault kv get secret/myapp

# Python client
import hvac
client = hvac.Client(url='http://vault:8200', token='my-token')
secrets = client.secrets.kv.v2.read_secret_version(path='myapp')
db_password = secrets['data']['data']['db_password']
```

---

## Environment Variables

```python
import os
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    secret_key: str
    redis_url: str = "redis://localhost:6379"
    debug: bool = False
    
    class Config:
        env_file = ".env"

settings = Settings()
```

```bash
# .env (NUNCA commitear)
DATABASE_URL=postgresql://user:pass@localhost/db
SECRET_KEY=super-secret-key
```

---

## Kubernetes Secrets

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: myapp-secrets
type: Opaque
data:
  db-password: c3VwZXItc2VjcmV0  # base64
---
# En deployment
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: myapp-secrets
      key: db-password
```

---

## Best Practices

| ✅ Hacer | ❌ No hacer |
|---------|-----------|
| Usar vault/secrets manager | Hardcodear secrets |
| Rotar secrets regularmente | Compartir por Slack |
| Encrypt at rest | Commitear .env |
| Least privilege | Usar root credentials |
| Audit access | Secrets en logs |

---

## Conceptos Relacionados

- [[Kubernetes Deployments]] - K8s secrets
- [[Django Security]] - Django secrets
- [[Docker Compose Production]] - Compose secrets

---

*"If your secrets are in Git, they're not secrets."*
