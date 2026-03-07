# n8n Lead Capture CRM 🎯

> Caso de uso: Capturar leads desde una Landing Page y sincronizar con CRM y Slack.

---

## Flujo Logic

```mermaid
graph TD
    Web[Webhook: New Lead] -->|POST JSON| Set[Validate Data]
    Set -->|Valid| Sheets[Save to Google Sheets]
    Set -->|Invalid| SlackErr[Alert Error]
    
    Sheets --> CRM[Add to Hubspot/Salesforce]
    CRM --> Slack[Notify Sales Team]
    Slack --> Email[Send Welcome Email]
```

## Paso a Paso

### 1. Webhook (Trigger)
- **Method:** POST
- **Payload:** `{ "name": "Juan", "email": "j@test.com", "source": "Landing A" }`

### 2. Set Node (Validation)
- Limpia strings (trim).
- Verifica formato de email (regex).

### 3. Google Sheets (Backup)
- Guarda el lead en una hoja "Raw Leads".
- Útil si el CRM falla o para auditoría.

### 4. CRM Integration (HubSpot)
- Busca si el contacto ya existe (Search by Email).
- Si no existe -> Create Contact.
- Si existe -> Update Contact.

### 5. Notifications
- **Slack:** Mensaje al canal `#leads` con detalles.
- **Email:** Envía correo de bienvenida al usuario ("Gracias por registrarte").

---

## Optimizaciones

- **Error Handling:** Si HubSpot falla, guardar en una hoja "Failed Sync" para reintentar luego.
- **Enrichment:** Usar Clearbit o LinkedIn para obtener más datos del lead antes de guardar.

---

## Conceptos Relacionados

- [[n8n Trigger Nodes]] - Webhooks
- [[n8n Action Nodes]] - integrations
