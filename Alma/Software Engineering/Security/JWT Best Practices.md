# JWT Best Practices 🎫

> JSON Web Tokens para autenticación stateless.

---

## Estructura JWT

```
┌─────────────────────────────────────────────────────────────────┐
│                         JWT Token                                │
├─────────────────────────────────────────────────────────────────┤
│  Header.Payload.Signature                                        │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Header (Base64)                                           │  │
│  │ { "alg": "HS256", "typ": "JWT" }                         │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ Payload (Base64)                                          │  │
│  │ { "sub": "123", "exp": 1234567890, "role": "admin" }     │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │ Signature                                                 │  │
│  │ HMACSHA256(header + "." + payload, secret)               │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Implementación

```python
# jwt_service.py
"""Servicio de JWT con mejores prácticas."""
from datetime import datetime, timedelta
from jose import jwt, JWTError
from pydantic import BaseModel
import logging

logger = logging.getLogger(__name__)

SECRET_KEY = "your-super-secret-key-min-256-bits"  # Usar env var
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 15
REFRESH_TOKEN_EXPIRE_DAYS = 7


class TokenPayload(BaseModel):
    sub: str
    exp: datetime
    iat: datetime
    type: str  # "access" or "refresh"


def create_access_token(user_id: str, extra_claims: dict = None) -> str:
    """Crea access token de corta duración."""
    now = datetime.utcnow()
    payload = {
        "sub": user_id,
        "iat": now,
        "exp": now + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES),
        "type": "access",
        **(extra_claims or {})
    }
    
    token = jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)
    logger.debug(f"Created access token for user {user_id}")
    return token


def create_refresh_token(user_id: str) -> str:
    """Crea refresh token de larga duración."""
    now = datetime.utcnow()
    payload = {
        "sub": user_id,
        "iat": now,
        "exp": now + timedelta(days=REFRESH_TOKEN_EXPIRE_DAYS),
        "type": "refresh",
    }
    
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def verify_token(token: str, expected_type: str = "access") -> TokenPayload:
    """Verifica y decodifica token."""
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        
        if payload.get("type") != expected_type:
            raise JWTError(f"Expected {expected_type} token")
        
        return TokenPayload(**payload)
        
    except JWTError as e:
        logger.warning(f"Token verification failed: {e}")
        raise


def create_token_pair(user_id: str, extra_claims: dict = None) -> dict:
    """Crea par de tokens (access + refresh)."""
    return {
        "access_token": create_access_token(user_id, extra_claims),
        "refresh_token": create_refresh_token(user_id),
        "token_type": "bearer",
        "expires_in": ACCESS_TOKEN_EXPIRE_MINUTES * 60,
    }
```

---

## Best Practices

| Practice | ❌ Incorrecto | ✅ Correcto |
|----------|---------------|-------------|
| **Expiración** | 24h+ | 15 min access, 7d refresh |
| **Secreto** | Hardcoded | Env variable, 256+ bits |
| **Algoritmo** | HS256 prod | RS256 o ES256 |
| **Payload** | Datos sensibles | Solo IDs |
| **Revocación** | No implementar | Blacklist en Redis |

---

## Blacklist con Redis

```python
# token_blacklist.py
"""Blacklist de tokens con Redis."""
import redis

redis_client = redis.Redis(host="localhost", port=6379, db=0)


def revoke_token(token: str, exp: datetime):
    """Revoca un token agregándolo a blacklist."""
    ttl = int((exp - datetime.utcnow()).total_seconds())
    if ttl > 0:
        redis_client.setex(f"blacklist:{token}", ttl, "1")


def is_token_revoked(token: str) -> bool:
    """Verifica si token está revocado."""
    return redis_client.exists(f"blacklist:{token}")
```

---

## Conceptos Relacionados

- [[OAuth 2.0 Deep Dive]] - Protocolo completo
- [[Redis Caching]] - Blacklist y caching
- [[FastAPI Zero to Hero]] - Auth en FastAPI
- [[Software Engineering]] - Índice principal

---

*"Stateless authentication at scale."*
