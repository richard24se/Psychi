# Integration Testing 🔗

> Probar interacción entre componentes.

---

## FastAPI + Database

```python
# test_integration.py
import pytest
from httpx import AsyncClient
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from main import app
from database import Base, get_session


@pytest.fixture(scope="function")
async def test_db():
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    
    async with AsyncSession(engine) as session:
        yield session
    
    await engine.dispose()


@pytest.fixture
async def client(test_db):
    app.dependency_overrides[get_session] = lambda: test_db
    
    async with AsyncClient(app=app, base_url="http://test") as ac:
        yield ac
    
    app.dependency_overrides.clear()


@pytest.mark.asyncio
async def test_create_and_get_user(client):
    # Create
    response = await client.post("/users", json={
        "email": "test@test.com",
        "name": "Test"
    })
    assert response.status_code == 201
    user_id = response.json()["id"]
    
    # Get
    response = await client.get(f"/users/{user_id}")
    assert response.status_code == 200
    assert response.json()["email"] == "test@test.com"
```

---

## Con Docker Compose

```python
# conftest.py
import pytest
from testcontainers.postgres import PostgresContainer


@pytest.fixture(scope="session")
def postgres():
    with PostgresContainer("postgres:15") as pg:
        yield pg.get_connection_url()
```

---

## Conceptos Relacionados

- [[Pytest Advanced]] - Framework
- [[TDD - Test Driven Development]] - Metodología
- [[Test Containers]] - Docker tests
- [[Software Engineering]] - Índice

---

*"Test components together."*
