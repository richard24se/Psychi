# n8n Webhook Patterns 🪝

> Patrones de seguridad y manejo de datos con Webhooks.

---

## 1. Async Response (Fire & Forget)

Para procesos largos donde el cliente no debe esperar.

**Configuración Trigger:** `Response Mode: On Received`.

```mermaid
sequenceDiagram
    Client->>Webhook: POST /start-job
    Webhook-->>Client: 200 OK "Job Started"
    Webhook->>HeavyProcess: Start 5min Task
    HeavyProcess->>Email: Send Result later
```

## 2. Sync Response (API Gateway)

Para construir APIs donde el cliente espera el resultado.

**Configuración Trigger:** `Response Mode: When Last Node Finishes`.

```mermaid
sequenceDiagram
    Client->>Webhook: GET /user/123
    Webhook->>DB: Select * From Users
    DB->>Format: JSON Transform
    Format-->>Webhook: Payload
    Webhook-->>Client: 200 OK { user: ... }
```

**Nodo Final:** Usa el nodo **Respond to Webhook** para definir explícitamente el status code y body.

---

## 3. Hash Validation (Security)

Validar que el request viene de una fuente confiable (ej: GitHub, Stripe) usando un header HMAC.

```javascript
// Code Node - Validation Logic
const crypto = require('crypto');

const secret = $vars.WEBHOOK_SECRET;
const signature = $input.params.header['x-hub-signature-256'];
const body = JSON.stringify($input.body);

const hmac = crypto.createHmac('sha256', secret);
const digest = 'sha256=' + hmac.update(body).digest('hex');

if (signature !== digest) {
  throw new Error('Invalid Signature');
}

return $input.all();
```

---

## 4. Route by Method/Path

Un solo workflow manejando múltiples endpoints.

1. **Trigger:** `Method: ANY`, `Path: /api/:resource`.
2. **Switch Node:** Switch sobre `$input.params.method` (GET, POST) o `$input.params.path`.

---

## Conceptos Relacionados

- [[n8n Trigger Nodes]] - Basics de webhooks
- [[n8n Action Nodes]] - Respond to Webhook
