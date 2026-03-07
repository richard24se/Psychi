# FastAPI Deep Dive ⚡

> FastAPI: framework async de Python para APIs modernas.

---

## Basics

```python
from fastapi import FastAPI, HTTPException, Depends
from pydantic import BaseModel

app = FastAPI(title="My API", version="1.0.0")

class User(BaseModel):
    name: str
    email: str
    age: int | None = None

@app.post("/users", response_model=User, status_code=201)
async def create_user(user: User):
    return user

@app.get("/users/{user_id}")
async def get_user(user_id: int):
    user = await db.get_user(user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user
```

---

## Dependencies

```python
from fastapi import Depends
from fastapi.security import HTTPBearer

security = HTTPBearer()

async def get_current_user(token: str = Depends(security)):
    user = verify_token(token.credentials)
    if not user:
        raise HTTPException(401, "Invalid token")
    return user

@app.get("/me")
async def me(user: User = Depends(get_current_user)):
    return user
```

---

## Background Tasks

```python
from fastapi import BackgroundTasks

@app.post("/send-email")
async def send_email(email: str, background_tasks: BackgroundTasks):
    background_tasks.add_task(send_email_async, email)
    return {"message": "Email queued"}
```

---

## Conceptos Relacionados

- [[Flask vs FastAPI]] - Comparison
- [[Flask RESTful APIs]] - Flask
- [[Django REST Framework]] - DRF

---

*"FastAPI: fast to code, fast to run."*
