# Harness CI/CD 🚀

> Plataforma moderna de CI/CD con AI-driven deployments.

---

## Conceptos

| Concepto | Descripción |
|----------|-------------|
| **Pipeline** | Flujo de CI/CD |
| **Stage** | Fase (Build, Test, Deploy) |
| **Step** | Acción individual |
| **Service** | App/microservicio a deployar |
| **Environment** | Target (dev, staging, prod) |
| **Infrastructure** | K8s cluster, VM, etc. |
| **Connector** | Integración (Docker, Git, Cloud) |

---

## Pipeline YAML

```yaml
pipeline:
  name: Deploy MyApp
  stages:
    - stage:
        name: Build
        type: CI
        spec:
          execution:
            steps:
              - step:
                  type: Run
                  name: Run Tests
                  spec:
                    command: pytest tests/
              - step:
                  type: BuildAndPushDockerRegistry
                  name: Build Docker
                  spec:
                    connectorRef: dockerhub
                    repo: myorg/myapp
                    tags:
                      - <+pipeline.sequenceId>
    - stage:
        name: Deploy to Production
        type: Deployment
        spec:
          serviceConfig:
            serviceRef: myapp
          infrastructure:
            environmentRef: production
            infrastructureDefinition:
              type: KubernetesDirect
          execution:
            steps:
              - step:
                  type: K8sRollingDeploy
                  name: Rolling Deploy
            rollbackSteps:
              - step:
                  type: K8sRollingRollback
                  name: Rollback
```

---

## Harness vs Jenkins

| Feature | Harness | Jenkins |
|---------|---------|---------|
| Setup | SaaS/managed | Self-hosted |
| Pipeline as Code | YAML | Groovy |
| AI rollback | ✅ | ❌ |
| Built-in GitOps | ✅ | Plugin |
| Learning curve | Baja | Media |

---

## Conceptos Relacionados

- [[Jenkins Pipelines]] - Jenkins
- [[Kubernetes Deployments]] - K8s
- [[Terraform Modules]] - IaC

---

*"Harness: intelligent CI/CD for the modern era."*
