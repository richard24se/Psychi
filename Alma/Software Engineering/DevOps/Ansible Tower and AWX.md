# Ansible Tower and AWX 🏢

> GUI y API para gestionar Ansible a escala empresarial.

---

## AWX vs Tower

| Feature | AWX | Tower |
|---------|-----|-------|
| **Costo** | Free (open source) | Enterprise (Red Hat) |
| **Soporte** | Comunidad | Red Hat |
| **RBAC** | ✅ | ✅ |
| **API REST** | ✅ | ✅ |
| **Workflows** | ✅ | ✅ |

---

## Conceptos Clave

| Concepto | Descripción |
|----------|-------------|
| **Project** | Repositorio Git con playbooks |
| **Inventory** | Hosts y grupos |
| **Template** | Configuración para ejecutar playbook |
| **Credential** | SSH keys, vault passwords, tokens |
| **Workflow** | Cadena de templates |
| **Schedule** | Ejecución programada |

---

## API REST

```bash
# Listar templates
curl -X GET https://tower.example.com/api/v2/job_templates/ \
  -H "Authorization: Bearer $TOKEN"

# Lanzar job
curl -X POST https://tower.example.com/api/v2/job_templates/5/launch/ \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"extra_vars": {"version": "2.0"}}'
```

---

## Workflow Example

```
[Update Code] → [Run Tests] → [Deploy Staging] → [Approval] → [Deploy Prod]
                    ↓ (fail)
              [Rollback] → [Notify]
```

---

## Conceptos Relacionados

- [[Ansible Fundamentals]] - Fundamentos
- [[Ansible Playbooks]] - Playbooks
- [[Jenkins Pipelines]] - CI/CD alternativa
- [[Harness CI/CD]] - Harness

---

*"AWX: enterprise Ansible management, for free."*
