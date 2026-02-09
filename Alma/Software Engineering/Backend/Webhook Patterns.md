# Webhook Patterns 🔔

> Recibir notificaciones de eventos externos.

---

## Receptor Básico

```python
from fastapi import FastAPI, Request, HTTPException
import hmac
import hashlib


@app.post("/webhooks/stripe")
async def stripe_webhook(request: Request):
    payload = await request.body()
    sig_header = request.headers.get("Stripe-Signature")
    
    # Verificar firma
    if not verify_signature(payload, sig_header):
        raise HTTPException(400, "Invalid signature")
    
    event = json.loads(payload)
    
    # Procesar evento
    await process_event(event)
    
    return {"status": "received"}
```

---

## Verificación de Firma

```python
def verify_signature(payload: bytes, signature: str, secret: str) -> bool:
    expected = hmac.new(
        secret.encode(),
        payload,
        hashlib.sha256
    ).hexdigest()
    
    return hmac.compare_digest(signature, f"sha256={expected}")
```

---

## Procesamiento Async

```python
from fastapi import BackgroundTasks


@app.post("/webhooks/github")
async def github_webhook(
    request: Request,
    background_tasks: BackgroundTasks
):
    event = await request.json()
    
    # Responder rápido, procesar después
    background_tasks.add_task(process_github_event, event)
    
    return {"status": "accepted"}
```

---

## Idempotency

```python
@app.post("/webhooks/payment")
async def payment_webhook(request: Request):
    event = await request.json()
    event_id = event["id"]
    
    # Evitar duplicados
    if await is_processed(event_id):
        return {"status": "already_processed"}
    
    await process_payment(event)
    await mark_processed(event_id)
    
    return {"status": "processed"}
```

---

## Conceptos Relacionados

- [[Background Tasks FastAPI]] - Async
- [[Idempotency]] - Duplicados
- [[Security Best Practices]] - Verification
- [[Software Engineering]] - Índice

---

*"Receive events, verify, process."*
