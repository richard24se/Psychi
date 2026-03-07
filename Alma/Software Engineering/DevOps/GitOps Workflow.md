# GitOps Workflow 🔄

> Gestión de infraestructura y deployments vía Git.

---

## Principios GitOps

| Principio | Descripción |
|-----------|-------------|
| **Declarativo** | Estado deseado en Git |
| **Versionado** | Git como fuente de verdad |
| **Automático** | Cambios auto-aplicados |
| **Auditable** | Git history = audit log |

---

## Flujo

```
Developer → PR → Review → Merge → ArgoCD detecta → Apply a K8s
```

---

## ArgoCD

```yaml
# application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/k8s-manifests
    targetRevision: main
    path: apps/myapp
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

## Repo Structure

```
k8s-manifests/
├── apps/
│   ├── myapp/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── kustomization.yaml
│   └── another-app/
├── infrastructure/
│   ├── monitoring/
│   └── ingress/
└── README.md
```

---

## Conceptos Relacionados

- [[Kubernetes Deployments]] - K8s
- [[Kubernetes Helm Charts]] - Helm
- [[Jenkins Pipelines]] - CI (pre-GitOps)

---

*"If it's not in Git, it doesn't exist."*
