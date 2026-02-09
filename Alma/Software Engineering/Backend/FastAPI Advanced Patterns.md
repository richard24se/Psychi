# FastAPI Advanced Patterns ⚡

> Patrones avanzados para APIs de producción.

---

## Dependency Injection Avanzada

```python
from fastapi import Depends, FastAPI
from typing import Annotated


class DatabaseSession:
    async def execute(self, query): ...


async def get_db() -> DatabaseSession:
    db = DatabaseSession()
    try:
        yield db
    finally:
        await db.close()


DB = Annotated[DatabaseSession, Depends(get_db)]


@app.get("/users")
async def get_users(db: DB):
    return await db.execute("SELECT * FROM users")
```

---

## Custom Exception Handlers

```python
from fastapi import FastAPI, HTTPException
from fastapi.responses import JSONResponse


class AppException(Exception):
    def __init__(self, code: str, message: str, status: int = 400):
        self.code = code
        self.message = message
        self.status = status


@app.exception_handler(AppException)
async def app_exception_handler(request, exc: AppException):
    return JSONResponse(
        status_code=exc.status,
        content={"error": exc.code, "message": exc.message}
    )
```

---

## Middleware

```python
from starlette.middleware.base import BaseHTTPMiddleware
import time


class TimingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        start = time.perf_counter()
        response = await call_next(request)
        duration = time.perf_counter() - start
        response.headers["X-Process-Time"] = str(duration)
        return response


app.add_middleware(TimingMiddleware)
```

---

## BackgroundTasks

```python
from fastapi import BackgroundTasks


def send_email(email: str, message: str):
    # Enviar email...
    pass


@app.post("/notify")
async def notify(email: str, background: BackgroundTasks):
    background.add_task(send_email, email, "Welcome!")
    return {"status": "queued"}
```

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - Fundamentos
- [[Dependency Injection FastAPI]] - DI patterns
- [[AsyncIO Deep Dive]] - Async
- [[Software Engineering]] - Índice

---

*"Production-ready APIs with FastAPI."*
