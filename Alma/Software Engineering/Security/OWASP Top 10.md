# OWASP Top 10 🛡️

> Las 10 vulnerabilidades de seguridad más críticas en aplicaciones web.

---

## 1. Broken Access Control

```python
# ❌ Vulnerable
@app.get("/users/{user_id}")
async def get_user(user_id: int):
    return await db.get_user(user_id)  # Sin verificar permisos

# ✅ Seguro
@app.get("/users/{user_id}")
async def get_user(user_id: int, current_user: User = Depends(get_current_user)):
    if current_user.id != user_id and not current_user.is_admin:
        raise HTTPException(403, "Forbidden")
    return await db.get_user(user_id)
```

---

## 2. Cryptographic Failures

```python
# ❌ Vulnerable
password_hash = hashlib.md5(password.encode()).hexdigest()

# ✅ Seguro
from passlib.context import CryptContext
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
password_hash = pwd_context.hash(password)
```

---

## 3. Injection

```python
# ❌ SQL Injection vulnerable
query = f"SELECT * FROM users WHERE id = {user_id}"

# ✅ Parameterized queries
from sqlalchemy import text
query = text("SELECT * FROM users WHERE id = :user_id")
result = await session.execute(query, {"user_id": user_id})
```

---

## 4. Insecure Design

```python
# ❌ Sin rate limiting en password reset
@app.post("/reset-password")
async def reset_password(email: str):
    await send_reset_email(email)

# ✅ Con rate limiting
from slowapi import Limiter
limiter = Limiter(key_func=get_remote_address)

@app.post("/reset-password")
@limiter.limit("3/minute")
async def reset_password(email: str, request: Request):
    await send_reset_email(email)
```

---

## 5. Security Misconfiguration

```python
# settings.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    debug: bool = False  # NUNCA True en prod
    allowed_hosts: list = ["api.example.com"]
    cors_origins: list = ["https://app.example.com"]  # No "*"
    
# main.py
app = FastAPI(docs_url=None if not settings.debug else "/docs")
```

---

## 6. Vulnerable Components

```bash
# Escanear dependencias
pip install safety
safety check

# Actualizar
pip install --upgrade package-name

# requirements.txt con versiones fijas
fastapi>=0.100.0,<0.101.0
```

---

## 7. Auth Failures

```python
# auth.py
from fastapi.security import OAuth2PasswordBearer
from jose import JWTError, jwt

# ✅ Tokens de corta duración
ACCESS_TOKEN_EXPIRE_MINUTES = 15
REFRESH_TOKEN_EXPIRE_DAYS = 7

# ✅ Verificar token completamente
async def verify_token(token: str):
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        if datetime.fromtimestamp(payload["exp"]) < datetime.utcnow():
            raise HTTPException(401, "Token expired")
        return payload
    except JWTError:
        raise HTTPException(401, "Invalid token")
```

---

## 8. Data Integrity Failures

```python
# ✅ Verificar integridad de datos
import hmac
import hashlib

def sign_data(data: str, secret: str) -> str:
    return hmac.new(secret.encode(), data.encode(), hashlib.sha256).hexdigest()

def verify_signature(data: str, signature: str, secret: str) -> bool:
    expected = sign_data(data, secret)
    return hmac.compare_digest(signature, expected)
```

---

## 9. Logging & Monitoring

```python
# ✅ Logging de seguridad
import logging

security_logger = logging.getLogger("security")

async def login(credentials):
    if not valid:
        security_logger.warning(f"Failed login attempt for {credentials.username}")
        raise HTTPException(401)
    
    security_logger.info(f"Successful login for {credentials.username}")
```

---

## 10. SSRF

```python
# ❌ Vulnerable a SSRF
@app.get("/fetch")
async def fetch_url(url: str):
    return await httpx.get(url)

# ✅ Validar URLs
from urllib.parse import urlparse

ALLOWED_HOSTS = ["api.example.com", "cdn.example.com"]

async def fetch_url(url: str):
    parsed = urlparse(url)
    if parsed.hostname not in ALLOWED_HOSTS:
        raise HTTPException(400, "URL not allowed")
    return await httpx.get(url)
```

---

## Conceptos Relacionados

- [[OAuth 2.0 Deep Dive]] - Autenticación segura
- [[JWT Best Practices]] - Tokens seguros
- [[API Security]] - Seguridad de APIs
- [[Software Engineering]] - Índice principal

---

*"Security is not a feature, it's a mindset."*
