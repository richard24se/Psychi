# TDD - Test Driven Development 🔴🟢🔵

> Escribir tests antes del código de producción.

---

## El Ciclo

```
┌─────────────────────────────────────────────────────────────────┐
│                    TDD Cycle: Red-Green-Refactor                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│       🔴 RED           🟢 GREEN         🔵 REFACTOR             │
│    ┌─────────┐      ┌─────────┐      ┌─────────┐               │
│    │ Write   │  →   │ Write   │  →   │ Clean   │               │
│    │ Failing │      │ Minimum │      │  Code   │               │
│    │  Test   │      │  Code   │      │         │               │
│    └─────────┘      └─────────┘      └─────────┘               │
│         ↑                                   │                   │
│         └───────────────────────────────────┘                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Ejemplo Práctico

```python
# test_calculator.py
"""TDD: Paso 1 - Escribir test que falla."""
import pytest

def test_add_two_numbers():
    """🔴 RED: Este test falla porque add() no existe."""
    result = add(2, 3)
    assert result == 5

def test_add_negative_numbers():
    """🔴 RED: Otro caso de uso."""
    result = add(-1, 1)
    assert result == 0
```

```python
# calculator.py
"""TDD: Paso 2 - Escribir código mínimo."""

def add(a: int, b: int) -> int:
    """🟢 GREEN: Implementación mínima que pasa los tests."""
    return a + b
```

```python
# calculator.py (refactored)
"""TDD: Paso 3 - Refactorizar."""
from typing import Union

Number = Union[int, float]

def add(a: Number, b: Number) -> Number:
    """🔵 REFACTOR: Código limpio con tipado."""
    return a + b
```

---

## TDD con FastAPI

```python
# test_api.py
"""TDD para API endpoint."""
import pytest
from httpx import AsyncClient


@pytest.mark.asyncio
async def test_create_user_returns_201():
    """🔴 RED: Endpoint no existe aún."""
    async with AsyncClient(app=app, base_url="http://test") as client:
        response = await client.post("/users", json={
            "email": "test@example.com",
            "name": "Test User"
        })
    
    assert response.status_code == 201
    assert "id" in response.json()


@pytest.mark.asyncio
async def test_create_user_duplicate_email_returns_400():
    """🔴 RED: Validación de duplicados."""
    async with AsyncClient(app=app, base_url="http://test") as client:
        # Crear primer usuario
        await client.post("/users", json={"email": "dup@test.com", "name": "A"})
        
        # Intentar duplicar
        response = await client.post("/users", json={"email": "dup@test.com", "name": "B"})
    
    assert response.status_code == 400
```

```python
# api.py
"""🟢 GREEN: Implementación que pasa los tests."""
from fastapi import FastAPI, HTTPException

app = FastAPI()
users_db = {}


@app.post("/users", status_code=201)
async def create_user(user: UserCreate):
    if user.email in users_db:
        raise HTTPException(400, "Email already exists")
    
    user_id = str(uuid4())
    users_db[user.email] = {"id": user_id, **user.dict()}
    
    return {"id": user_id, **user.dict()}
```

---

## Reglas de TDD

| Regla | Descripción |
|-------|-------------|
| **No code without test** | No escribir código sin test que falle |
| **Minimal code** | Solo escribir código para pasar el test |
| **One test at a time** | Un test a la vez |
| **Refactor often** | Limpiar después de green |
| **Fast tests** | Tests deben correr rápido |

---

## Anti-patterns

| ❌ Anti-pattern | ✅ Correcto |
|-----------------|-------------|
| Escribir código primero | Test primero |
| Tests que dependen de orden | Tests independientes |
| Muchos tests a la vez | Un test a la vez |
| Saltar refactor | Refactorizar siempre |
| Tests lentos | Mocks y tests unitarios |

---

## Conceptos Relacionados

- [[Pytest Advanced]] - Framework de testing
- [[Unit Testing Deep Dive]] - Tests unitarios
- [[BDD - Behavior Driven Development]] - Testing de comportamiento
- [[Software Engineering]] - Índice principal

---

*"Test first, code second, refactor always."*
