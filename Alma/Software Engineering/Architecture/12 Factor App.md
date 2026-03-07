# 12 Factor App ☁️

> Los 12 factores para aplicaciones cloud-native.

---

## Factores

| # | Factor | Descripción |
|---|--------|-------------|
| I | Codebase | Un repo, múltiples deploys |
| II | Dependencies | Declarar y aislar |
| III | Config | En environment variables |
| IV | Backing services | Tratar como attached resources |
| V | Build, release, run | Separar estrictamente |
| VI | Processes | Stateless, share-nothing |
| VII | Port binding | Exportar via puerto |
| VIII | Concurrency | Scale via processes |
| IX | Disposability | Start rápido, shutdown graceful |
| X | Dev/prod parity | Mantener similar |
| XI | Logs | Tratar como event streams |
| XII | Admin processes | Run como one-off |

---

## Ejemplo

```python
# Factor III: Config
import os
DATABASE_URL = os.environ['DATABASE_URL']  # ✅
# DATABASE_URL = "postgres://..."          # ❌

# Factor VI: Stateless
# ✅ Store session in Redis
# ❌ Store session in memory

# Factor IX: Graceful shutdown
import signal
signal.signal(signal.SIGTERM, graceful_shutdown)
```

---

## Conceptos Relacionados

- [[Docker Multi-Stage Builds]] - Docker
- [[Kubernetes Deployments]] - K8s
- [[Cloud Architecture Patterns]] - Cloud patterns

---

*"Build cloud-native apps the right way."*
