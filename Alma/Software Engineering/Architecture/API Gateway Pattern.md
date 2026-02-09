# API Gateway Pattern 🚪

> Entrada única a microservicios.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                     API Gateway Pattern                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Clients ──→ API Gateway ──→ Microservices                      │
│                  │                                              │
│            ┌─────┴─────┐                                        │
│            ▼           ▼                                        │
│         Auth      Rate Limit                                    │
│         Routing   Logging                                       │
│         Transform Caching                                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## FastAPI Gateway

```python
from fastapi import FastAPI, Request, Depends
import httpx


app = FastAPI()

SERVICES = {
    "users": "http://users-service:8000",
    "orders": "http://orders-service:8000",
    "products": "http://products-service:8000"
}


@app.api_route("/{service}/{path:path}", methods=["GET", "POST", "PUT", "DELETE"])
async def gateway(service: str, path: str, request: Request):
    if service not in SERVICES:
        raise HTTPException(404, "Service not found")
    
    url = f"{SERVICES[service]}/{path}"
    
    async with httpx.AsyncClient() as client:
        response = await client.request(
            method=request.method,
            url=url,
            headers=dict(request.headers),
            content=await request.body()
        )
    
    return Response(
        content=response.content,
        status_code=response.status_code,
        headers=dict(response.headers)
    )
```

---

## Kong / AWS API Gateway

```yaml
# Kong declarative config
services:
  - name: users-service
    url: http://users:8000
    routes:
      - name: users-route
        paths:
          - /api/users
    plugins:
      - name: rate-limiting
        config:
          minute: 100
      - name: jwt
```

---

## Conceptos Relacionados

- [[Microservices Patterns]] - Patrones
- [[Service Discovery]] - Discovery
- [[Rate Limiting]] - Throttling
- [[Software Engineering]] - Índice

---

*"One door to many services."*
