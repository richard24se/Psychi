# Kubernetes Basics ☸️

> Orquestación de contenedores a escala.

---

## Conceptos Core

```
┌─────────────────────────────────────────────────────────────────┐
│                         Kubernetes Cluster                       │
├─────────────────────────────────────────────────────────────────┤
│  Control Plane                                                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐          │
│  │API Server│ │Scheduler │ │Controller│ │  etcd    │          │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘          │
├─────────────────────────────────────────────────────────────────┤
│  Worker Nodes                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Node 1                    │ Node 2                       │   │
│  │ ┌───────┐ ┌───────┐      │ ┌───────┐ ┌───────┐         │   │
│  │ │Pod A  │ │Pod B  │      │ │Pod C  │ │Pod D  │         │   │
│  │ └───────┘ └───────┘      │ └───────┘ └───────┘         │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Deployment

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fastapi-app
  labels:
    app: fastapi
spec:
  replicas: 3
  selector:
    matchLabels:
      app: fastapi
  template:
    metadata:
      labels:
        app: fastapi
    spec:
      containers:
      - name: fastapi
        image: myapp:v1.0.0
        ports:
        - containerPort: 8000
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: database-url
```

---

## Service

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: fastapi-service
spec:
  selector:
    app: fastapi
  type: ClusterIP
  ports:
  - port: 80
    targetPort: 8000
```

---

## ConfigMap y Secret

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: "INFO"
  CACHE_TTL: "3600"

---
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
stringData:
  database-url: "postgresql://user:pass@db/app"
  api-key: "secret-key-here"
```

---

## Ingress

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: fastapi-service
            port:
              number: 80
```

---

## Comandos Esenciales

```bash
# Aplicar configuración
kubectl apply -f deployment.yaml

# Ver pods
kubectl get pods

# Ver logs
kubectl logs -f pod-name

# Escalar
kubectl scale deployment fastapi-app --replicas=5

# Rollback
kubectl rollout undo deployment/fastapi-app

# Port forward
kubectl port-forward svc/fastapi-service 8000:80
```

---

## Conceptos Relacionados

- [[Docker Containerization]] - Containers base
- [[CI-CD Pipelines]] - Deploy a K8s
- [[Microservices Patterns]] - Arquitectura
- [[Software Engineering]] - Índice principal

---

*"Kubernetes: Production-grade container orchestration."*
