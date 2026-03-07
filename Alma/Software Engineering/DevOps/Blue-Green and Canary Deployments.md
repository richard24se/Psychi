# Blue-Green and Canary Deployments 🚀

> Estrategias de deployment de zero-downtime.

---

## Blue-Green

```
                    ┌─────────────┐
                    │ Load Balancer│
                    └──────┬──────┘
                           │
              ┌────────────┴────────────┐
              │                         │
        ┌─────┴─────┐            ┌─────┴─────┐
        │  Blue v1  │            │  Green v2  │
        │  (Active) │            │  (Standby) │
        └───────────┘            └───────────┘
              │                         │
              └── Swap traffic ─────────┘
```

---

## Canary

```
        100% → v1  ──→  95% v1 / 5% v2  ──→  100% v2
                          │
                     Monitor metrics
                     Error rate OK?
                          │
                    Yes: Roll forward
                    No: Roll back
```

---

## Kubernetes

```yaml
# Canary with Istio
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
spec:
  http:
  - route:
    - destination:
        host: myapp
        subset: stable
      weight: 95
    - destination:
        host: myapp
        subset: canary
      weight: 5
```

---

## Comparación

| Estrategia | Riesgo | Rollback | Costo |
|-----------|--------|----------|-------|
| Recreate | Alto | Lento | Bajo |
| Rolling | Medio | Medio | Bajo |
| Blue-Green | Bajo | Inmediato | 2x infra |
| Canary | Bajo | Rápido | + monitoring |

---

## Conceptos Relacionados

- [[Kubernetes Deployments]] - K8s
- [[GitHub Actions]] - CI/CD
- [[Cloud Load Balancing]] - Load balancing

---

*"Deploy with confidence, not fear."*
