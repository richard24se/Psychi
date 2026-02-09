# OAuth2 Implementation 🔐

> Autenticación y autorización con OAuth2.

---

## Flujos

```
┌─────────────────────────────────────────────────────────────────┐
│                     OAuth2 Flows                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Authorization Code  │  Client Credentials │  Password          │
│  ──────────────────  │  ─────────────────  │  ────────          │
│  User + Browser      │  Server-to-server   │  Trusted client    │
│  Most secure         │  No user            │  ⚠️ Legacy         │
│                                                                  │
│  PKCE                │  Refresh Token      │  Implicit          │
│  ────                │  ─────────────      │  ────────          │
│  Mobile/SPA security │  Long sessions      │  ⚠️ Deprecated    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Authorization Code + PKCE

```python
import secrets
import hashlib
import base64


# 1. Generate PKCE
code_verifier = secrets.token_urlsafe(64)
code_challenge = base64.urlsafe_b64encode(
    hashlib.sha256(code_verifier.encode()).digest()
).decode().rstrip("=")


# 2. Authorization URL
auth_url = f"""
{auth_server}/authorize?
client_id={client_id}&
redirect_uri={redirect_uri}&
response_type=code&
scope=openid profile&
code_challenge={code_challenge}&
code_challenge_method=S256
"""


# 3. Exchange code for tokens
async def exchange_code(code: str):
    response = await httpx.post(
        f"{auth_server}/token",
        data={
            "grant_type": "authorization_code",
            "code": code,
            "redirect_uri": redirect_uri,
            "client_id": client_id,
            "code_verifier": code_verifier
        }
    )
    return response.json()
```

---

## FastAPI OAuth2

```python
from fastapi.security import OAuth2PasswordBearer


oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")


@app.get("/protected")
async def protected(token: str = Depends(oauth2_scheme)):
    user = await verify_token(token)
    return {"user": user}
```

---

## Conceptos Relacionados

- [[JWT Authentication]] - Tokens
- [[API Security]] - Security
- [[RBAC]] - Authorization
- [[Software Engineering]] - Índice

---

*"Secure delegation of access."*
