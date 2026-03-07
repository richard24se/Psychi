# Webhook Patterns 🪝

> Patrones de implementación de webhooks.

---

## Implementación

```python
from fastapi import FastAPI, Request, HTTPException
import hmac
import hashlib

app = FastAPI()

WEBHOOK_SECRET = os.environ['WEBHOOK_SECRET']

def verify_signature(payload: bytes, signature: str) -> bool:
    expected = hmac.new(WEBHOOK_SECRET.encode(), payload, hashlib.sha256).hexdigest()
    return hmac.compare_digest(f"sha256={expected}", signature)

@app.post("/webhooks/github")
async def github_webhook(request: Request):
    payload = await request.body()
    signature = request.headers.get("X-Hub-Signature-256", "")
    
    if not verify_signature(payload, signature):
        raise HTTPException(401, "Invalid signature")
    
    event = request.headers.get("X-GitHub-Event")
    data = await request.json()
    
    # Process asynchronously
    await process_webhook.delay(event, data)
    return {"status": "accepted"}
```

---

## Best Practices

| Practice | Descripción |
|----------|-------------|
| Verify signatures | HMAC validation |
| Respond fast (200) | Process async |
| Idempotent | Handle duplicates |
| Retry logic | Exponential backoff |
| Logging | Log all events |

---

## Conceptos Relacionados

- [[API Security]] - Security
- [[REST API Design Best Practices]] - REST
- [[Event-Driven Architecture]] - Events

---

*"Webhooks: push, don't poll."*
