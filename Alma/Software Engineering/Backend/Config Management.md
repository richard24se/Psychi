# Config Management 🔧

> Gestionar configuración de aplicaciones.

---

## Pydantic Settings

```python
from pydantic_settings import BaseSettings
from pydantic import Field
from functools import lru_cache


class Settings(BaseSettings):
    # Database
    database_url: str = Field(alias='DATABASE_URL')
    db_pool_size: int = 5
    
    # Redis
    redis_url: str = "redis://localhost:6379"
    
    # API
    api_key: str
    debug: bool = False
    
    # App
    app_name: str = "MyApp"
    version: str = "1.0.0"
    
    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"
        case_sensitive = False


@lru_cache
def get_settings() -> Settings:
    return Settings()


settings = get_settings()
```

---

## .env File

```bash
# .env
DATABASE_URL=postgresql://user:pass@localhost/db
API_KEY=secret-key
DEBUG=false
REDIS_URL=redis://localhost:6379
```

---

## Environment-Specific

```python
from enum import Enum


class Environment(str, Enum):
    DEVELOPMENT = "development"
    STAGING = "staging"
    PRODUCTION = "production"


class Settings(BaseSettings):
    environment: Environment = Environment.DEVELOPMENT
    
    @property
    def is_production(self) -> bool:
        return self.environment == Environment.PRODUCTION


# Use different .env files
# .env.development, .env.staging, .env.production
```

---

## FastAPI Integration

```python
from fastapi import Depends


@app.get("/info")
async def info(settings: Settings = Depends(get_settings)):
    return {"app": settings.app_name, "version": settings.version}
```

---

## Conceptos Relacionados

- [[HashiCorp Vault]] - Secrets
- [[Docker Containerization]] - Env vars
- [[12 Factor App]] - Config
- [[Software Engineering]] - Índice

---

*"Configure once, run anywhere."*
