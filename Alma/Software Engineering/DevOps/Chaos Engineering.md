# Chaos Engineering 🌪️

> Probar la resiliencia del sistema inyectando fallos.

---

## Principios

| Principio | Descripción |
|-----------|-------------|
| Build hypothesis | "System will handle X" |
| Vary real-world events | Network, CPU, disk |
| Run in production | Con guardrails |
| Automate | Continuous chaos |
| Minimize blast radius | Start small |

---

## Herramientas

| Tool | Plataforma |
|------|-----------|
| Chaos Monkey | AWS (Netflix) |
| LitmusChaos | Kubernetes |
| Gremlin | SaaS (any) |
| Chaos Toolkit | Python (any) |
| ToxiProxy | Network proxy |

---

## Chaos Toolkit

```python
# experiment.json
{
    "title": "API handles database failure",
    "steady-state-hypothesis": {
        "probes": [{
            "type": "probe",
            "name": "api-responds",
            "provider": {"type": "http", "url": "http://api:8000/health"}
        }]
    },
    "method": [{
        "type": "action",
        "name": "kill-database",
        "provider": {"type": "process", "path": "docker", "arguments": ["stop", "postgres"]}
    }]
}
```

---

## Conceptos Relacionados

- [[Incident Response]] - Incident response
- [[Prometheus and Grafana]] - Monitoring
- [[Kubernetes Deployments]] - K8s

---

*"Break things on purpose, so they don't break by accident."*
