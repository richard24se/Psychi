# ArgoCD GitOps 🔄

> GitOps para Kubernetes con ArgoCD.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                      GitOps Flow                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Git Repo ───push───→ ArgoCD ───sync───→ Kubernetes            │
│     │                    │                    │                 │
│  manifests/          Watches                Deploys             │
│  helm/               Changes                Apps                │
│  kustomize/                                                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Application

```yaml
# application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/repo
    targetRevision: HEAD
    path: k8s/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

---

## Helm App

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-helm-app
spec:
  source:
    repoURL: https://github.com/org/charts
    path: charts/my-app
    helm:
      values: |
        replicas: 3
        image:
          tag: v1.0.0
      valueFiles:
        - values-prod.yaml
```

---

## CLI

```bash
argocd app create my-app --repo https://github.com/... --path k8s/
argocd app sync my-app
argocd app diff my-app
```

---

## Conceptos Relacionados

- [[Kubernetes Basics]] - K8s
- [[Helm Charts]] - Helm
- [[GitOps]] - Metodología
- [[Software Engineering]] - Índice

---

*"Git is the source of truth."*
