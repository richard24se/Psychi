# Kubernetes Helm Charts ⎈

> Package manager para Kubernetes: templates reutilizables.

---

## Estructura

```
mychart/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl
│   └── NOTES.txt
└── charts/           # Dependencies
```

---

## values.yaml

```yaml
replicaCount: 3
image:
  repository: myregistry/myapp
  tag: "1.2.3"
  pullPolicy: IfNotPresent
service:
  type: ClusterIP
  port: 80
resources:
  limits:
    cpu: 500m
    memory: 512Mi
```

---

## Template

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "mychart.fullname" . }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        resources:
          {{- toYaml .Values.resources | nindent 10 }}
```

---

## Comandos

```bash
helm install myapp ./mychart
helm install myapp ./mychart -f production.yaml
helm upgrade myapp ./mychart --set image.tag=2.0.0
helm rollback myapp 1
helm list
helm uninstall myapp
```

---

## Conceptos Relacionados

- [[Kubernetes Deployments]] - Deployments
- [[Kubernetes Services and Networking]] - Services
- [[GitOps Workflow]] - GitOps con Helm

---

*"Helm: the package manager Kubernetes deserved."*
