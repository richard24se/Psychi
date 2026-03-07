# n8n Security 🔒

> Prácticas para asegurar tu instancia automatizada.

---

## User Management

| Variable | Descripción |
|----------|-------------|
| `N8N_BASIC_AUTH_ACTIVE=true` | Authentication básica para acceder a la UI. |
| `N8N_USER_MANAGEMENT_DISABLED=false` | Habilita sistema de usuarios y roles (Owner, Member). |
| `N8N_EMAIL_MODE=smtp` | Habilita reset password por email. |

## Credenciales

- **Encryption Key:** n8n encripta credenciales en la DB. Si cambias la key, pierdes el acceso a todas.
- **Scope:** Las credenciales pueden ser compartidas con usuarios específicos (en Team Edition).

## Ejecución Segura

- **Code Node Sandbox:** Por defecto, los nodos Code corren en un sandbox (vm2).
  - Riesgo: acceso a variables de entorno si no se limitan.
- **External Modules:** Bloquea módulos npm no deseados.
  - `NODE_FUNCTION_ALLOW_EXTERNAL=lodash,moment` (Solo permite estos).
- **Private Network:** Si n8n está en tu VPC, puede acceder a DBs internas sin exponerlas a internet.

---

## Conceptos Relacionados

- [[n8n Deployment]] - SSL/TLS
- [[n8n Webhook Patterns]] - Validar firmas HMAC
