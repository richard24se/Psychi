# Error Handling Patterns 🚨

> Manejo robusto de errores en APIs.

---

## Exception Hierarchy

```python
from fastapi import HTTPException


class AppException(Exception):
    """Base exception."""
    def __init__(self, message: str, code: str = "INTERNAL_ERROR", status: int = 500):
        self.message = message
        self.code = code
        self.status = status


class NotFoundError(AppException):
    def __init__(self, resource: str, id: str):
        super().__init__(
            message=f"{resource} with id {id} not found",
            code="NOT_FOUND",
            status=404
        )


class ValidationError(AppException):
    def __init__(self, message: str):
        super().__init__(message=message, code="VALIDATION_ERROR", status=400)


class AuthorizationError(AppException):
    def __init__(self):
        super().__init__(message="Unauthorized", code="UNAUTHORIZED", status=401)
```

---

## Exception Handler

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
import logging

logger = logging.getLogger(__name__)


@app.exception_handler(AppException)
async def app_exception_handler(request: Request, exc: AppException):
    logger.warning(f"AppException: {exc.code} - {exc.message}")
    
    return JSONResponse(
        status_code=exc.status,
        content={
            "error": {
                "code": exc.code,
                "message": exc.message
            }
        }
    )


@app.exception_handler(Exception)
async def generic_exception_handler(request: Request, exc: Exception):
    logger.exception("Unhandled exception")
    
    return JSONResponse(
        status_code=500,
        content={
            "error": {
                "code": "INTERNAL_ERROR",
                "message": "An unexpected error occurred"
            }
        }
    )
```

---

## Usage

```python
@app.get("/users/{id}")
async def get_user(id: str):
    user = await db.get_user(id)
    if not user:
        raise NotFoundError("User", id)
    return user
```

---

## Conceptos Relacionados

- [[FastAPI Advanced Patterns]] - Patterns
- [[Logging Best Practices]] - Logging
- [[API Design]] - API design
- [[Software Engineering]] - Índice

---

*"Fail gracefully, inform clearly."*
