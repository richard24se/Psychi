# Incident Response 🚨

> Plan de respuesta a incidentes de seguridad.

---

## Fases

| Fase | Acciones |
|------|---------|
| **Preparation** | Runbooks, team on-call, tools |
| **Detection** | Alertas, anomaly detection |
| **Containment** | Aislar, limitar daño |
| **Eradication** | Remover causa raíz |
| **Recovery** | Restaurar servicios |
| **Lessons Learned** | Post-mortem, mejoras |

---

## Severity Levels

| Level | Descripción | Response Time |
|-------|------------|--------------|
| **SEV1** | Data breach, system down | < 15 min |
| **SEV2** | Degradación severa | < 1 hora |
| **SEV3** | Impacto menor | < 4 horas |
| **SEV4** | Sin impacto actual | Next business day |

---

## Post-Mortem Template

```markdown
## Incident: [Title]
**Date:** YYYY-MM-DD
**Duration:** X hours
**Severity:** SEV-X

### Summary
What happened and impact.

### Timeline
- HH:MM - Detection
- HH:MM - Response
- HH:MM - Resolution

### Root Cause
Why it happened.

### Action Items
- [ ] Fix root cause
- [ ] Add monitoring
- [ ] Update runbook
```

---

## Conceptos Relacionados

- [[Prometheus and Grafana]] - Monitoring
- [[Cloud Monitoring and Alerting]] - Alerting
- [[OWASP Top 10 Security]] - Security

---

*"It's not if, but when. Be prepared."*
