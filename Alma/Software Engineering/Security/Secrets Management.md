# Secrets Management 🔑

> Gestionar secretos de forma segura.

---

## Problema

```python
# ❌ NUNCA
API_KEY = "sk-abc123..."  # Hardcoded

# ❌ NUNCA
# .env commiteado al repo
```

---

## Soluciones

```
┌─────────────────────────────────────────────────────────────────┐
│                 Secrets Management Options                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Development        │  Production                                │
│  ───────────        │  ──────────                                │
│  .env files         │  Vault / Cloud Secrets                    │
│  (gitignored)       │  Secrets Manager                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## AWS Secrets Manager

```python
import boto3


def get_secret(secret_name: str) -> dict:
    client = boto3.client("secretsmanager")
    
    response = client.get_secret_value(SecretId=secret_name)
    
    return json.loads(response["SecretString"])


# Uso
secrets = get_secret("prod/myapp/api-keys")
api_key = secrets["API_KEY"]
```

---

## HashiCorp Vault

```python
import hvac


client = hvac.Client(url="http://vault:8200", token=vault_token)

# Leer secreto
secret = client.secrets.kv.v2.read_secret_version(
    path="myapp/api-keys"
)
api_key = secret["data"]["data"]["API_KEY"]
```

---

## Docker Secrets

```yaml
# docker-compose.yml
services:
  api:
    secrets:
      - db_password
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password

secrets:
  db_password:
    external: true
```

---

## Best Practices

- Rotar secrets regularmente
- Audit logging de accesos
- Least privilege
- Encrypt at rest

---

## Conceptos Relacionados

- [[Environment Variables]] - Env vars
- [[AWS IAM]] - IAM
- [[Docker Security]] - Containers
- [[Software Engineering]] - Índice

---

*"Secrets stay secret."*
