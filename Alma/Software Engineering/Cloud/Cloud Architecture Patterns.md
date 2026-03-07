# Cloud Architecture Patterns ☁️

> Patrones de diseño para aplicaciones cloud-native.

---

## Patrones Fundamentales

| Patrón | Descripción | Cuándo |
|--------|-------------|--------|
| **Microservices** | Servicios pequeños e independientes | Apps complejas |
| **Serverless** | Sin servidores que gestionar | Event-driven |
| **Event-Driven** | Comunicación via eventos | Desacoplamiento |
| **CQRS** | Separar lectura/escritura | Alto throughput |
| **Saga** | Transacciones distribuidas | Multi-service |
| **Circuit Breaker** | Tolerancia a fallos | Resilience |

---

## Multi-Region

```
Region US-East          Region EU-West
┌──────────────┐       ┌──────────────┐
│   App (3)    │       │   App (3)    │
│   Cache      │       │   Cache      │
│   DB Primary │──────→│  DB Replica  │
└──────────────┘       └──────────────┘
        ↑                      ↑
        └──── Global LB ──────┘
```

---

## 12-Factor App

| Factor | Principio |
|--------|-----------|
| I. Codebase | Un repo, múltiples deploys |
| II. Dependencies | Declarar y aislar |
| III. Config | En environment variables |
| IV. Backing services | Tratar como recursos |
| V. Build/release/run | Separar etapas |
| VI. Processes | Stateless |
| VII. Port binding | Self-contained |
| VIII. Concurrency | Scale via processes |
| IX. Disposability | Fast startup/shutdown |
| X. Dev/prod parity | Mantener similares |
| XI. Logs | Tratar como streams |
| XII. Admin | Procesos one-off |

---

## Conceptos Relacionados

- [[GCP Cloud Run]] - Serverless
- [[Kubernetes Deployments]] - K8s
- [[Event-Driven Architecture]] - Eventos

---

*"Design for failure, scale for success."*
