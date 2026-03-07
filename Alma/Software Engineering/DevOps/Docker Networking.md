# Docker Networking 🐳🌐

> Networking en Docker: bridge, host, overlay, DNS.

---

## Network Types

| Driver | Uso |
|--------|-----|
| **bridge** | Default, containers en mismo host |
| **host** | Comparte network del host |
| **overlay** | Multi-host (Swarm/K8s) |
| **none** | Sin networking |
| **macvlan** | MAC address directo |

---

## Crear y Usar

```bash
docker network create mynetwork
docker run --network mynetwork --name api myapp
docker run --network mynetwork --name db postgres

# Containers se comunican por nombre
# api → http://db:5432
```

---

## Docker Compose Networking

```yaml
services:
  web:
    networks:
      - frontend
      - backend
  api:
    networks:
      - backend
  db:
    networks:
      - backend

networks:
  frontend:
  backend:
    internal: true  # No internet access
```

---

## Conceptos Relacionados

- [[Docker Multi-Stage Builds]] - Docker builds
- [[Docker Compose Production]] - Compose
- [[Kubernetes Services and Networking]] - K8s networking

---

*"Docker networking: connect your containers."*
