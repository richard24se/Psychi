# Load Balancing Patterns ⚖️

> Distribuir carga entre múltiples instancias.

---

## Estrategias

```
┌─────────────────────────────────────────────────────────────────┐
│                  Load Balancing Strategies                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Round Robin    │  Least Connections │  Weighted                │
│  ────────────   │  ────────────────  │  ────────                │
│  A → B → C →    │  Send to server    │  A(3) > B(2) > C(1)     │
│  A → B → ...    │  with fewest conn  │  Proportional            │
│                                                                  │
│  IP Hash        │  Random            │  Health-Aware            │
│  ───────        │  ──────            │  ────────────            │
│  Same client    │  Random pick       │  Skip unhealthy          │
│  same server    │                    │  servers                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Nginx

```nginx
upstream backend {
    least_conn;
    
    server app1:8000 weight=3;
    server app2:8000 weight=2;
    server app3:8000 weight=1;
    
    server backup:8000 backup;
}

server {
    location /api {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## Kubernetes

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 8000
```

---

## Python Implementation

```python
import random


class LoadBalancer:
    def __init__(self, servers: list):
        self.servers = servers
        self.index = 0
    
    def round_robin(self):
        server = self.servers[self.index]
        self.index = (self.index + 1) % len(self.servers)
        return server
    
    def random_pick(self):
        return random.choice(self.servers)
```

---

## Conceptos Relacionados

- [[Kubernetes Basics]] - K8s LB
- [[API Gateway Pattern]] - Gateway
- [[Microservices Patterns]] - Patterns
- [[Software Engineering]] - Índice

---

*"Spread the load, increase reliability."*
