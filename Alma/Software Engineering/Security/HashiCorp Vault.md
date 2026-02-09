# HashiCorp Vault 🔐

> Gestión centralizada de secrets.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                        Vault Server                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  App ─────token─────→ Vault ─────→ Secret Storage               │
│                         │                                       │
│                   ┌─────┴─────┐                                 │
│               Auth Backend   Secrets Engine                      │
│               (Token, K8s)   (KV, DB, PKI)                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## CLI

```bash
# Iniciar server (dev)
vault server -dev

# Escribir secret
vault kv put secret/myapp db_password=supersecret

# Leer secret  
vault kv get secret/myapp
vault kv get -field=db_password secret/myapp
```

---

## Python Client

```python
import hvac


client = hvac.Client(url='http://vault:8200', token='my-token')

# Escribir
client.secrets.kv.v2.create_or_update_secret(
    path='myapp/config',
    secret=dict(database_url='postgres://...', api_key='xxx')
)

# Leer
secret = client.secrets.kv.v2.read_secret_version(path='myapp/config')
db_url = secret['data']['data']['database_url']
```

---

## Kubernetes Auth

```python
# Autenticación con ServiceAccount de K8s
client = hvac.Client(url='http://vault:8200')

with open('/var/run/secrets/kubernetes.io/serviceaccount/token') as f:
    jwt = f.read()

client.auth.kubernetes.login(role='my-role', jwt=jwt)
```

---

## Conceptos Relacionados

- [[AWS Secrets Manager]] - AWS alternativa
- [[Kubernetes Secrets]] - K8s secrets
- [[OAuth 2.0 Deep Dive]] - Auth
- [[Software Engineering]] - Índice

---

*"Manage secrets, not files."*
