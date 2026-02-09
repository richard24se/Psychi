# SQL Injection Prevention 💉

> Prevenir inyección SQL.

---

## Problema

```python
# ❌ VULNERABLE
username = request.query_params["user"]
query = f"SELECT * FROM users WHERE username = '{username}'"
db.execute(query)

# Input: ' OR '1'='1
# Query: SELECT * FROM users WHERE username = '' OR '1'='1'
# Resultado: Devuelve TODOS los usuarios
```

---

## Parameterized Queries

```python
# ✅ SEGURO
username = request.query_params["user"]
query = "SELECT * FROM users WHERE username = ?"
db.execute(query, (username,))


# SQLAlchemy
from sqlalchemy import text


async def get_user(username: str):
    query = text("SELECT * FROM users WHERE username = :username")
    await session.execute(query, {"username": username})
```

---

## ORM (Más Seguro)

```python
# ✅ SQLAlchemy ORM - seguro por defecto
user = await session.query(User).filter(User.username == username).first()


# ✅ Pydantic + FastAPI - validación
from pydantic import BaseModel, Field


class UserQuery(BaseModel):
    username: str = Field(max_length=50, pattern="^[a-zA-Z0-9_]+$")


@app.get("/user")
async def get_user(query: UserQuery = Depends()):
    return await db.get_user(query.username)
```

---

## Stored Procedures

```sql
-- Más seguro, pero menos flexible
CREATE FUNCTION get_user(p_username TEXT)
RETURNS TABLE (...) AS $$
    SELECT * FROM users WHERE username = p_username;
$$ LANGUAGE SQL;
```

---

## Conceptos Relacionados

- [[Input Validation]] - Validation
- [[OWASP Top 10]] - Security
- [[SQLAlchemy Async]] - ORM
- [[Software Engineering]] - Índice

---

*"Never trust user input."*
