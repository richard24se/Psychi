# Kubernetes Deployments 🚢

> Deployments, Services, y estrategias en Kubernetes.

---

## Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  labels:
    app: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: myregistry/myapp:1.2.3
        ports:
        - containerPort: 8000
        resources:
          requests:
            cpu: "250m"
            memory: "256Mi"
          limits:
            cpu: "500m"
            memory: "512Mi"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: myapp-secrets
              key: database-url
```

---

## Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  selector:
    app: myapp
  type: ClusterIP
  ports:
  - port: 80
    targetPort: 8000
```

---

## Comandos

```bash
kubectl apply -f deployment.yaml
kubectl get pods
kubectl logs -f deployment/myapp
kubectl rollout status deployment/myapp
kubectl rollout undo deployment/myapp           # Rollback
kubectl scale deployment/myapp --replicas=5
kubectl exec -it pod/myapp-xxx -- /bin/sh
```

---

## Conceptos Relacionados

- [[Kubernetes Services and Networking]] - Networking
- [[Kubernetes Helm Charts]] - Helm
- [[Docker Multi-Stage Builds]] - Docker

---

*"Kubernetes: container orchestration at scale."*
