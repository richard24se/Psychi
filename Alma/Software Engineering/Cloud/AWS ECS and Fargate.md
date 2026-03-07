# AWS ECS and Fargate 🐳

> Container orchestration con AWS ECS y Fargate (serverless containers).

---

## Task Definition

```json
{
  "family": "myapp",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "containerDefinitions": [{
    "name": "myapp",
    "image": "123456.dkr.ecr.us-east-1.amazonaws.com/myapp:latest",
    "portMappings": [{"containerPort": 8000}],
    "environment": [{"name": "ENV", "value": "production"}],
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/myapp",
        "awslogs-region": "us-east-1"
      }
    }
  }]
}
```

---

## ECS vs EKS vs Fargate

| Feature | ECS | EKS | Fargate |
|---------|-----|-----|---------|
| Orchestrator | AWS native | Kubernetes | Serverless |
| Server mgmt | EC2 instances | EC2/managed | ❌ None |
| Complexity | Baja | Alta | Muy baja |
| Pricing | EC2 costs | EC2 + control plane | Per task |

---

## Conceptos Relacionados

- [[Kubernetes Deployments]] - K8s alternativa
- [[Docker Multi-Stage Builds]] - Docker
- [[AWS Lambda Functions]] - Serverless

---

*"Fargate: containers without thinking about servers."*
