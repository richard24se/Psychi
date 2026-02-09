# OAuth 2.0 Deep Dive 🔐

> Protocolo de autorización para acceso seguro a APIs.

---

## Flujos de OAuth 2.0

```
┌─────────────────────────────────────────────────────────────────┐
│                    OAuth 2.0 Flows                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Authorization Code (más seguro, para web apps)                 │
│  ┌──────┐  1.Auth  ┌──────┐  2.Code  ┌──────┐                 │
│  │ User │ ───────→ │ Auth │ ───────→ │ App  │                 │
│  └──────┘          │Server│ ←─────── └──────┘                 │
│                    └──────┘  3.Token                            │
│                                                                  │
│  Client Credentials (para M2M/APIs)                             │
│  ┌──────┐  credentials  ┌──────┐  token  ┌──────┐             │
│  │ App  │ ────────────→ │ Auth │ ──────→ │ API  │             │
│  └──────┘               └──────┘         └──────┘             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Authorization Code Flow

```python
# oauth_client.py
"""Cliente OAuth 2.0 con Authorization Code."""
from urllib.parse import urlencode
import httpx
import secrets
import logging

logger = logging.getLogger(__name__)


class OAuth2Client:
    """Cliente OAuth 2.0."""
    
    def __init__(
        self,
        client_id: str,
        client_secret: str,
        auth_url: str,
        token_url: str,
        redirect_uri: str
    ):
        self.client_id = client_id
        self.client_secret = client_secret
        self.auth_url = auth_url
        self.token_url = token_url
        self.redirect_uri = redirect_uri
        self.state = secrets.token_urlsafe(32)
    
    def get_authorization_url(self, scopes: list[str]) -> str:
        """Genera URL de autorización."""
        params = {
            "client_id": self.client_id,
            "redirect_uri": self.redirect_uri,
            "response_type": "code",
            "scope": " ".join(scopes),
            "state": self.state,
        }
        return f"{self.auth_url}?{urlencode(params)}"
    
    async def exchange_code(self, code: str, state: str) -> dict:
        """Intercambia código por tokens."""
        if state != self.state:
            raise ValueError("Invalid state parameter")
        
        async with httpx.AsyncClient() as client:
            response = await client.post(
                self.token_url,
                data={
                    "grant_type": "authorization_code",
                    "code": code,
                    "redirect_uri": self.redirect_uri,
                    "client_id": self.client_id,
                    "client_secret": self.client_secret,
                }
            )
            response.raise_for_status()
            
            tokens = response.json()
            logger.info("Successfully exchanged code for tokens")
            return tokens
    
    async def refresh_token(self, refresh_token: str) -> dict:
        """Refresca el access token."""
        async with httpx.AsyncClient() as client:
            response = await client.post(
                self.token_url,
                data={
                    "grant_type": "refresh_token",
                    "refresh_token": refresh_token,
                    "client_id": self.client_id,
                    "client_secret": self.client_secret,
                }
            )
            response.raise_for_status()
            return response.json()
```

---

## Client Credentials Flow

```python
# client_credentials.py
"""Client Credentials para M2M."""
import httpx
from datetime import datetime, timedelta
import logging

logger = logging.getLogger(__name__)


class ServiceClient:
    """Cliente para autenticación M2M."""
    
    def __init__(
        self,
        client_id: str,
        client_secret: str,
        token_url: str
    ):
        self.client_id = client_id
        self.client_secret = client_secret
        self.token_url = token_url
        self._token = None
        self._expires_at = None
    
    async def get_token(self) -> str:
        """Obtiene token, refrescando si es necesario."""
        if self._is_token_valid():
            return self._token
        
        async with httpx.AsyncClient() as client:
            response = await client.post(
                self.token_url,
                data={
                    "grant_type": "client_credentials",
                    "client_id": self.client_id,
                    "client_secret": self.client_secret,
                }
            )
            response.raise_for_status()
            
            data = response.json()
            self._token = data["access_token"]
            self._expires_at = datetime.now() + timedelta(
                seconds=data["expires_in"] - 60  # Buffer
            )
            
            logger.info("Obtained new access token")
            return self._token
    
    def _is_token_valid(self) -> bool:
        return (
            self._token is not None and
            self._expires_at is not None and
            datetime.now() < self._expires_at
        )
```

---

## FastAPI OAuth2

```python
# fastapi_oauth.py
"""OAuth2 con FastAPI."""
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jose import JWTError, jwt
import logging

logger = logging.getLogger(__name__)

app = FastAPI()

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")


async def get_current_user(token: str = Depends(oauth2_scheme)):
    """Valida token y retorna usuario."""
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id = payload.get("sub")
        if user_id is None:
            raise HTTPException(status_code=401, detail="Invalid token")
        return {"id": user_id}
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")


@app.post("/token")
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    """Endpoint de login que retorna tokens."""
    user = authenticate_user(form_data.username, form_data.password)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid credentials")
    
    access_token = create_access_token(data={"sub": user.id})
    return {"access_token": access_token, "token_type": "bearer"}


@app.get("/me")
async def read_me(current_user: dict = Depends(get_current_user)):
    """Endpoint protegido."""
    return current_user
```

---

## Conceptos Relacionados

- [[JWT Best Practices]] - Tokens JWT
- [[FastAPI Zero to Hero]] - OAuth en FastAPI
- [[API Security]] - Seguridad de APIs
- [[Software Engineering]] - Índice principal

---

*"OAuth 2.0: Industry-standard protocol for authorization."*
