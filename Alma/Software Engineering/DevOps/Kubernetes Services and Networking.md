# Kubernetes Services and Networking 🌐

> Services, Ingress, y networking en Kubernetes.

---

## Tipos de Service

| Tipo | Descripción | Uso |
|------|-------------|-----|
| **ClusterIP** | IP interna del cluster | Comunicación interna |
| **NodePort** | Puerto en cada nodo (30000-32767) | Dev/testing |
| **LoadBalancer** | Load balancer externo (cloud) | Producción |
| **ExternalName** | Alias DNS | Redirect externo |

---

## Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    cert-manager.io/cluster-issuer: letsencrypt
spec:
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
```

---

## Network Policies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
spec:
  podSelector:
    matchLabels:
      app: database
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: backend
    ports:
    - port: 5432
```

---

## Conceptos Relacionados

- [[Kubernetes Deployments]] - Deployments
- [[Kubernetes Helm Charts]] - Helm
- [[Nginx Configuration]] - Nginx

---

*"In K8s, networking is policy."*
