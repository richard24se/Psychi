# Helm Charts ⛵

> Package manager para Kubernetes.

---

## Estructura

```
my-chart/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── _helpers.tpl
```

---

## Chart.yaml

```yaml
apiVersion: v2
name: my-app
description: My application chart
version: 1.0.0
appVersion: "1.0"
dependencies:
  - name: redis
    version: "17.x.x"
    repository: https://charts.bitnami.com/bitnami
```

---

## values.yaml

```yaml
replicaCount: 3

image:
  repository: my-app
  tag: latest
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  host: my-app.example.com

resources:
  limits:
    memory: 256Mi
    cpu: 100m
```

---

## Template

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-app.fullname" . }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: {{ .Values.service.port }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

---

## Comandos

```bash
helm create my-chart
helm install my-release ./my-chart
helm upgrade my-release ./my-chart -f prod-values.yaml
helm rollback my-release 1
```

---

## Conceptos Relacionados

- [[Kubernetes Basics]] - K8s
- [[ArgoCD]] - GitOps
- [[Kustomize]] - Alternativa
- [[Software Engineering]] - Índice

---

*"Kubernetes package manager."*
