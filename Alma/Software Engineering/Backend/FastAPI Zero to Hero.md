# FastAPI Zero to Hero 🚀

> Framework web moderno, rápido y con tipado automático.

---

## Contenido

1. [Instalación](#instalación)
2. [Hello World](#hello-world)
3. [Path y Query Parameters](#path-y-query-parameters)
4. [Request Body con Pydantic](#request-body-con-pydantic)
5. [Dependency Injection](#dependency-injection)
6. [Middleware](#middleware)
7. [Background Tasks](#background-tasks)

---

## Instalación

```bash
pip install fastapi uvicorn[standard]
```

---

## Hello World

```python
# main.py
"""FastAPI básico."""
from fastapi import FastAPI
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = FastAPI(
    title="Mi API",
    description="API de ejemplo",
    version="1.0.0"
)


@app.get("/")
async def root():
    """Endpoint raíz."""
    return {"message": "Hello World"}


@app.get("/health")
async def health_check():
    """Health check."""
    return {"status": "healthy"}


# Ejecutar: uvicorn main:app --reload
```

---

## Path y Query Parameters

```python
# routes.py
"""Path y Query parameters."""
from fastapi import FastAPI, Query, Path, HTTPException
from typing import Optional, List

app = FastAPI()


# Path parameters
@app.get("/users/{user_id}")
async def get_user(
    user_id: int = Path(..., title="ID del usuario", ge=1)
):
    """
    Obtiene usuario por ID.
    
    - **user_id**: ID numérico >= 1
    """
    if user_id > 100:
        raise HTTPException(status_code=404, detail="User not found")
    return {"user_id": user_id, "name": f"User {user_id}"}


# Query parameters
@app.get("/items")
async def list_items(
    skip: int = Query(0, ge=0, description="Items a saltar"),
    limit: int = Query(10, ge=1, le=100, description="Máximo de items"),
    search: Optional[str] = Query(None, min_length=3),
    tags: List[str] = Query([])
):
    """Lista items con paginación y filtros."""
    return {
        "skip": skip,
        "limit": limit,
        "search": search,
        "tags": tags
    }


# Múltiples path parameters
@app.get("/users/{user_id}/items/{item_id}")
async def get_user_item(user_id: int, item_id: int):
    return {"user_id": user_id, "item_id": item_id}
```

---

## Request Body con Pydantic

```python
# schemas.py
"""Schemas Pydantic para validación."""
from pydantic import BaseModel, Field, EmailStr, validator
from typing import Optional, List
from datetime import datetime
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
            raise ValueError("Password must have uppercase")
        return v
    
    class Config:
        json_schema_extra = {
            "example": {
                "email": "user@example.com",
                "name": "John Doe",
                "password": "SecurePass123",
                "role": "user"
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
        from_attributes = True  # Para usar con ORM


# routes.py
from fastapi import FastAPI
from schemas import UserCreate, UserResponse

app = FastAPI()


@app.post("/users", response_model=UserResponse, status_code=201)
async def create_user(user: UserCreate):
    """Crea un nuevo usuario."""
    # Simular creación
    return {
        "id": 1,
        "email": user.email,
        "name": user.name,
        "role": user.role,
        "created_at": datetime.now()
    }
```

---

## Dependency Injection

```python
# dependencies.py
"""Sistema de Dependency Injection."""
from fastapi import Depends, HTTPException, Header
from typing import Annotated
import logging

logger = logging.getLogger(__name__)


# Dependencia simple
async def get_db():
    """Obtiene conexión a BD."""
    db = DatabaseSession()
    try:
        yield db
    finally:
        db.close()


# Dependencia con parámetros
def get_pagination(
    skip: int = 0,
    limit: int = 10
) -> dict:
    return {"skip": skip, "limit": limit}


# Dependencia de autenticación
async def get_current_user(
    authorization: str = Header(...)
) -> dict:
    """Valida token y retorna usuario."""
    if not authorization.startswith("Bearer "):
        raise HTTPException(401, "Invalid auth header")
    
    token = authorization.replace("Bearer ", "")
    # Validar token...
    return {"id": 1, "email": "user@example.com"}


# Type alias para dependencias
CurrentUser = Annotated[dict, Depends(get_current_user)]
DB = Annotated[DatabaseSession, Depends(get_db)]


# Uso en endpoints
@app.get("/me")
async def get_me(current_user: CurrentUser):
    """Retorna usuario actual."""
    return current_user


@app.get("/items")
async def list_items(
    db: DB,
    pagination: dict = Depends(get_pagination)
):
    """Lista items con dependencias."""
    return db.query(Item).offset(pagination["skip"]).limit(pagination["limit"]).all()
```

---

## Middleware

```python
# middleware.py
"""Middleware para logging, CORS, etc."""
from fastapi import FastAPI, Request
from fastapi.middleware.cors import CORSMiddleware
from starlette.middleware.base import BaseHTTPMiddleware
import time
import logging

logger = logging.getLogger(__name__)

app = FastAPI()


# CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"]
)


# Middleware personalizado
class LoggingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        start = time.time()
        
        response = await call_next(request)
        
        duration = time.time() - start
        logger.info(
            f"{request.method} {request.url.path} "
            f"- {response.status_code} - {duration:.3f}s"
        )
        
        return response


app.add_middleware(LoggingMiddleware)


# Middleware funcional
@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    start = time.time()
    response = await call_next(request)
    response.headers["X-Process-Time"] = str(time.time() - start)
    return response
```

---

## Background Tasks

```python
# background.py
"""Tareas en background."""
from fastapi import FastAPI, BackgroundTasks
import logging

logger = logging.getLogger(__name__)

app = FastAPI()


def send_email(email: str, message: str):
    """Envía email (tarea pesada)."""
    import time
    time.sleep(5)  # Simular envío
    logger.info(f"Email sent to {email}")


def process_data(data: dict):
    """Procesa datos en background."""
    logger.info(f"Processing: {data}")
    # Procesamiento pesado...


@app.post("/notifications")
async def send_notification(
    email: str,
    message: str,
    background_tasks: BackgroundTasks
):
    """Envía notificación en background."""
    background_tasks.add_task(send_email, email, message)
    return {"status": "scheduled"}


@app.post("/process")
async def process(data: dict, background_tasks: BackgroundTasks):
    """Procesa datos sin bloquear."""
    background_tasks.add_task(process_data, data)
    return {"status": "processing"}
```

---

## Conceptos Relacionados

- [[Redis Caching]] - Caching para FastAPI
- [[AsyncIO Deep Dive]] - Async en FastAPI
- [[Clean Architecture]] - Arquitectura limpia
- [[05-Dependency Inversion Principle]] - DI en FastAPI
- [[SQLAlchemy Async]] - ORM asíncrono
- [[Software Engineering]] - Índice principal

---

*"FastAPI: High performance, easy to learn, fast to code."*
