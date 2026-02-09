# Pydantic Deep Dive 📝

> Validación de datos con tipado estricto en Python.

---

## Modelos Básicos

```python
# models.py
"""Modelos Pydantic básicos."""
from pydantic import BaseModel, Field, EmailStr, validator
from datetime import datetime
from typing import Optional, List
from enum import Enum


class UserRole(str, Enum):
    ADMIN = "admin"
    USER = "user"
    GUEST = "guest"


class UserCreate(BaseModel):
    """Schema para crear usuario."""
    email: EmailStr
    name: str = Field(..., min_length=2, max_length=50)
    password: str = Field(..., min_length=8)
    role: UserRole = UserRole.USER
    tags: List[str] = []
    
    @validator("password")
    def password_strength(cls, v):
        if not any(c.isupper() for c in v):
            raise ValueError("Password must contain uppercase")
        if not any(c.isdigit() for c in v):
            raise ValueError("Password must contain digit")
        return v
    
    class Config:
        json_schema_extra = {
            "example": {
                "email": "user@example.com",
                "name": "John Doe",
                "password": "SecurePass123"
            }
        }


class UserResponse(BaseModel):
    """Schema de respuesta."""
    id: int
    email: EmailStr
    name: str
    role: UserRole
    created_at: datetime
    
    class Config:
        from_attributes = True  # ORM mode
```

---

## Pydantic Settings

```python
# settings.py
"""Configuración con Pydantic Settings."""
from pydantic_settings import BaseSettings
from functools import lru_cache


class Settings(BaseSettings):
    """Configuración de la aplicación."""
    
    # General
    app_name: str = "MyAPI"
    debug: bool = False
    
    # Database
    database_url: str
    database_pool_size: int = 5
    
    # Redis
    redis_url: str = "redis://localhost:6379"
    
    # Auth
    secret_key: str
    access_token_expire_minutes: int = 15
    
    # External APIs
    openai_api_key: str | None = None
    
    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"
        case_sensitive = False


@lru_cache
def get_settings() -> Settings:
    """Singleton para settings."""
    return Settings()


# Uso
settings = get_settings()
print(settings.database_url)
```

---

## Validadores Avanzados

```python
# validators.py
"""Validadores personalizados."""
from pydantic import BaseModel, field_validator, model_validator
from typing import Self


class Transaction(BaseModel):
    amount: float
    currency: str
    source_account: str
    target_account: str
    
    @field_validator("amount")
    @classmethod
    def amount_positive(cls, v: float) -> float:
        if v <= 0:
            raise ValueError("Amount must be positive")
        return round(v, 2)
    
    @field_validator("currency")
    @classmethod
    def currency_valid(cls, v: str) -> str:
        allowed = ["USD", "EUR", "PEN"]
        if v.upper() not in allowed:
            raise ValueError(f"Currency must be one of {allowed}")
        return v.upper()
    
    @model_validator(mode="after")
    def validate_accounts(self) -> Self:
        if self.source_account == self.target_account:
            raise ValueError("Source and target must differ")
        return self
```

---

## Serialización

```python
# serialization.py
"""Serialización avanzada."""
from pydantic import BaseModel
from datetime import datetime


class User(BaseModel):
    id: int
    name: str
    email: str
    password: str
    created_at: datetime
    
    class Config:
        # Excluir campos
        json_schema_extra = {"exclude": {"password"}}


user = User(
    id=1, name="Test", email="test@test.com",
    password="secret", created_at=datetime.now()
)

# Serializar
json_str = user.model_dump_json(exclude={"password"})
dict_data = user.model_dump(exclude_none=True)

# Deserializar
user2 = User.model_validate_json(json_str)
user3 = User.model_validate(dict_data)
```

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - Pydantic + FastAPI
- [[SQLAlchemy Async]] - ORM integration
- [[Data Validation]] - Patrones de validación
- [[Software Engineering]] - Índice principal

---

*"Data validation using Python type hints."*
