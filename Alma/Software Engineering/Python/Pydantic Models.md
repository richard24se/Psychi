# Pydantic Models 📋

> Validación de datos y serialización con Pydantic v2.

---

## Modelo Básico

```python
from pydantic import BaseModel, Field, validator
from datetime import datetime

class User(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True)
    
    name: str = Field(min_length=2, max_length=100)
    email: str = Field(pattern=r'^[\w\.-]+@[\w\.-]+\.\w+$')
    age: int | None = Field(default=None, ge=0, le=150)
    created_at: datetime = Field(default_factory=datetime.utcnow)
    
    @validator('email')
    def email_lowercase(cls, v):
        return v.lower()
```

---

## Nested Models

```python
class Address(BaseModel):
    street: str
    city: str
    country: str = "PE"

class UserWithAddress(BaseModel):
    name: str
    addresses: list[Address] = []
    
    @property
    def primary_address(self) -> Address | None:
        return self.addresses[0] if self.addresses else None
```

---

## Settings

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    model_config = ConfigDict(env_file='.env')
    
    database_url: str
    redis_url: str = "redis://localhost:6379"
    debug: bool = False
    api_key: str = Field(alias='API_KEY')
```

---

## Conceptos Relacionados

- [[FastAPI Deep Dive]] - FastAPI
- [[TypeScript Best Practices]] - Type safety
- [[Data Quality and Testing]] - Validation

---

*"Pydantic: data validation, Python way."*
