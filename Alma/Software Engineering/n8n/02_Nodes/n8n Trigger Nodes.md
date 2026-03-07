# n8n Trigger Nodes ⚡

> Nodos que inician la ejecución de un workflow.

---

## Tipos de Triggers

```mermaid
graph TD
    Trigger[Trigger Node]
    
    Trigger --> Time["Time Based"]
    Trigger --> Event["Event Based"]
    Trigger --> Webhook["Webhook / HTTP"]
    Trigger --> Manual["Manual / Test"]
    
    Time --> Cron["Schedule / Cron"]
    Time --> Interval[Interval]
    
    Event --> App["App Events"]
    Event --> File["File System Watch"]
    Event --> Email["Email Trigger (IMAP)"]
    
    Webhook --> POST["HTTP POST/GET"]
    Webhook --> Form["Form Warning"]
    
    App --> Github["GitHub (Push/PR)"]
    App --> Stripe["Stripe (Payment)"]
    App --> Slack["Slack (Command)"]
```

---

## Webhook Trigger

El trigger más versátil. Convierte tu workflow en una API.

### Configuración
- **Path:** `/webhook/mi-ruta`
- **Method:** GET, POST, etc.
- **Authentication:** 
  - None (Público)
  - Basic Auth (Usuario/Pass)
  - Header Auth (API Key custom)
- **Response Mode:**
  - *On Receipt:* Responde 200 OK inmediatamente.
  - *Last Node:* Espera a que termine el workflow y devuelve el último JSON.

> [!TIP]
> Usa `Last Node` para construir APIs síncronas (ej: Chatbots). Usa `On Receipt` para procesos asíncronos largos (ETL, Syncs).

---

## Schedule Trigger (Cron)

Ejecuta workflows periódicamente.

| Opción | Cron Expression |
|--------|----------------|
| Cada minuto | `* * * * *` |
| Cada hora | `0 * * * *` |
| Diario 9am | `0 9 * * *` |
| Lun-Vie 9am | `0 9 * * 1-5` |

---

## App Triggers (Polling vs Webhook)

Algunos triggers de aplicaciones funcionan por **Webhook** (instántaneo) y otros por **Polling** (consulta periódica).

- **GitHub Trigger:** Webhook (Real-time).
- **Google Sheets Trigger:** Polling (Pregunta cada X minutos si hay filas nuevas).

> [!NOTE]
> Los triggers de Polling consumen más recursos si el intervalo es muy corto.

---

## Conceptos Relacionados

- [[n8n Webhook Patterns]] - Patrones avanzados de webhooks
- [[n8n Action Nodes]] - Qué hacer después del trigger
