# Environment Variables Management 🔐

> Gestión segura de variables de entorno.

---

## Python

```python
# .env
DATABASE_URL=postgresql://user:pass@localhost/db
SECRET_KEY=my-secret-key
DEBUG=false

# Load with python-dotenv
from dotenv import load_dotenv
import os

load_dotenv()
DATABASE_URL = os.getenv('DATABASE_URL')

# Pydantic Settings
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    model_config = ConfigDict(env_file='.env')
    database_url: str
    secret_key: str
    debug: bool = False
```

---

## Best Practices

| ✅ Hacer | ❌ No Hacer |
|---------|-----------|
| .env en .gitignore | Commit .env |
| .env.example en repo | Hardcode secrets |
| Validar al startup | Ignorar missing vars |
| Diferentes per env | Mismo secret en dev/prod |

---

## Conceptos Relacionados

- [[Secrets Management]] - Vault
- [[Docker Multi-Stage Builds]] - Docker ENV
- [[12 Factor App]] - Factor III

---

*"Config belongs in the environment, not the code."*
