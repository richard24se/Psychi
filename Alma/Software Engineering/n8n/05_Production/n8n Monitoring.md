# n8n Monitoring 📊

> Observabilidad para tus workflows.

---

## Logging

- **Execution Log:** Visible en la UI.
  - Configura `EXECUTIONS_DATA_PRUNE=true` (ej: 14 días) para no llenar la DB.
- **App Logs:** Stdout del contenedor Docker (`docker logs n8n -f`).
  - Nivel configurable: `N8N_LOG_LEVEL=info` (debug, warn, error).

## Health Checks

Endpoint para Load Balancers: `GET /healthz`

- Retorna `200 OK` si el servidor está listo.
- Retorna `503` si está iniciando o DB desconectada.

## External Monitoring (Sentry / Datadog)

Puedes configurar n8n para enviar errores de sistema (crash del proceso) a Sentry.
- `SENTRY_DSN=https://...`

Para errores de workflows, usa el patrón **Global Error Workflow**.

---

## Conceptos Relacionados

- [[n8n Error Handling]] - Workflows de error
- [[n8n Deployment]] - Logs en producción
