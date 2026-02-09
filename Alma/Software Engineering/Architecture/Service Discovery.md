# Service Discovery 🔍

> Encontrar servicios dinámicamente.

---

## Patrones

```
┌─────────────────────────────────────────────────────────────────┐
│                   Service Discovery                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Client-Side              │  Server-Side                        │
│  ────────────             │  ───────────                        │
│  Client → Registry        │  Client → LB → Service              │
│       └→ Service          │          ↑                          │
│                           │       Registry                      │
│                                                                  │
│  DNS-Based                │  Service Mesh                       │
│  ─────────                │  ────────────                       │
│  service.namespace        │  Envoy/Istio sidecar               │
│                           │  handles routing                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Consul

```python
import consul


c = consul.Consul()

# Registrar servicio
c.agent.service.register(
    name='my-api',
    service_id='my-api-1',
    address='10.0.0.5',
    port=8000,
    check=consul.Check.http('http://10.0.0.5:8000/health', interval='10s')
)

# Descubrir servicio
_, services = c.health.service('my-api', passing=True)
for service in services:
    address = service['Service']['Address']
    port = service['Service']['Port']
    print(f"Found: {address}:{port}")
```

---

## Kubernetes DNS

```python
# En K8s, nombres de servicio son DNS
# Format: <service-name>.<namespace>.svc.cluster.local

async with httpx.AsyncClient() as client:
    response = await client.get("http://users-service.default.svc.cluster.local/users")
```

---

## Docker Compose

```yaml
services:
  api:
    image: my-api
    deploy:
      replicas: 3
  
  nginx:
    image: nginx
    depends_on:
      - api
    # nginx can resolve 'api' to all replicas
```

---

## Conceptos Relacionados

- [[Microservices Patterns]] - Patterns
- [[Kubernetes Basics]] - K8s
- [[API Gateway Pattern]] - Gateway
- [[Software Engineering]] - Índice

---

*"Find services, not addresses."*
