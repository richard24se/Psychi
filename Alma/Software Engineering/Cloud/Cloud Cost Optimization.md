# Cloud Cost Optimization 💰

> Estrategias para reducir costos en la nube.

---

## Estrategias

| Estrategia | Ahorro Potencial |
|-----------|-----------------|
| Right-sizing instances | 30-60% |
| Reserved/Committed use | 40-75% |
| Spot/Preemptible instances | 60-90% |
| Auto-scaling | 20-40% |
| Storage lifecycle | 30-50% |
| Serverless migration | Variable |

---

## Right-Sizing

```bash
# AWS: Compute Optimizer
aws compute-optimizer get-ec2-instance-recommendations

# GCP: Recommender
gcloud recommender recommendations list \
  --recommender=google.compute.instance.MachineTypeRecommender
```

---

## Reserved vs Spot

| Tipo | Descuento | Compromiso | Riesgo |
|------|-----------|-----------|--------|
| On-Demand | 0% | Ninguno | Ninguno |
| Reserved (1y) | 30-40% | 1 año | Bajo |
| Reserved (3y) | 50-60% | 3 años | Medio |
| Spot/Preemptible | 60-90% | Ninguno | Interrupción |

---

## Best Practices

- Usar auto-scaling (min=1, max=10)
- Eliminar recursos idle (EBS, IPs, LBs)
- Usar S3 lifecycle policies
- Serverless para cargas variables
- Tags para cost allocation
- Revisar billing mensualmente

---

## Conceptos Relacionados

- [[Cloud Architecture Patterns]] - Architecture
- [[GCP Cloud Run]] - Serverless pricing
- [[AWS Lambda Functions]] - Pay per invocation
- [[Cloud Monitoring and Alerting]] - Usage monitoring

---

*"The cheapest resource is the one you don't use."*
