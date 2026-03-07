# Multi-Cloud Strategy 🌐

> Diseño y estrategias para arquitectura multi-cloud.

---

## Cuándo Multi-Cloud

| ✅ Razones válidas | ❌ Razones malas |
|-------------------|-----------------|
| Requisito regulatorio | "Evitar vendor lock-in" (suele ser más caro) |
| M&A (herencia de stacks) | Usar el "mejor" de cada cloud |
| DR/redundancia crítica | Porque sí |
| Servicios únicos (BigQuery, Lambda@Edge) | Complejidad innecesaria |

---

## Estrategias

| Estrategia | Descripción |
|-----------|-------------|
| **Primary + DR** | Un cloud principal, otro para disaster recovery |
| **Best of Breed** | Servicios específicos de cada cloud |
| **Workload Split** | Diferentes apps en diferentes clouds |

---

## Herramientas Multi-Cloud

| Herramienta | Función |
|------------|---------|
| Terraform | IaC multi-cloud |
| Kubernetes | Container orchestration |
| Consul | Service mesh |
| Vault | Secrets management |

---

## Conceptos Relacionados

- [[Cloud Architecture Patterns]] - Patterns
- [[Terraform Modules]] - IaC
- [[Kubernetes Deployments]] - K8s

---

*"Multi-cloud is a strategy, not a goal."*
