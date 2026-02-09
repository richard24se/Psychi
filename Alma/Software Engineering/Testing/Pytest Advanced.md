# Pytest Advanced 🧪

> Framework de testing con fixtures y plugins avanzados.

---

## Fixtures

```python
# conftest.py
"""Fixtures compartidas para tests."""
import pytest
from httpx import AsyncClient
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from main import app
from database import Base


@pytest.fixture(scope="session")
def event_loop():
    """Event loop para tests async."""
    import asyncio
    loop = asyncio.new_event_loop()
    yield loop
    loop.close()


@pytest.fixture(scope="function")
async def db_session():
    """Session de BD para cada test."""
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    
    async with AsyncSession(engine) as session:
        yield session
    
    await engine.dispose()


@pytest.fixture
async def client():
    """Cliente HTTP async para tests."""
    async with AsyncClient(app=app, base_url="http://test") as ac:
        yield ac


@pytest.fixture
def sample_user():
    """Usuario de ejemplo."""
    return {
        "email": "test@example.com",
        "name": "Test User",
        "password": "SecurePass123"
    }
```

---

## Tests Async

```python
# test_api.py
"""Tests de API con pytest-asyncio."""
import pytest


@pytest.mark.asyncio
async def test_create_user(client, sample_user):
    """Test de creación de usuario."""
    response = await client.post("/users", json=sample_user)
    
    assert response.status_code == 201
    data = response.json()
    assert data["email"] == sample_user["email"]
    assert "id" in data


@pytest.mark.asyncio
async def test_get_user_not_found(client):
    """Test de usuario no encontrado."""
    response = await client.get("/users/999")
    
    assert response.status_code == 404


@pytest.mark.asyncio
async def test_login_success(client, sample_user):
    """Test de login exitoso."""
    # Crear usuario primero
    await client.post("/users", json=sample_user)
    
    # Login
    response = await client.post("/token", data={
        "username": sample_user["email"],
        "password": sample_user["password"]
    })
    
    assert response.status_code == 200
    assert "access_token" in response.json()
```

---

## Parametrize

```python
# test_parametrize.py
"""Tests parametrizados."""
import pytest


@pytest.mark.parametrize("email,expected", [
    ("valid@email.com", True),
    ("invalid", False),
    ("@nodomain", False),
    ("user@domain.co", True),
])
def test_email_validation(email, expected):
    """Test validación de email."""
    result = validate_email(email)
    assert result == expected


@pytest.mark.parametrize("a,b,expected", [
    (2, 3, 5),
    (0, 0, 0),
    (-1, 1, 0),
    (100, 200, 300),
])
def test_addition(a, b, expected):
    """Test de suma con múltiples casos."""
    assert add(a, b) == expected
```

---

## Mocking

```python
# test_mocking.py
"""Tests con mocks."""
import pytest
from unittest.mock import AsyncMock, patch, MagicMock


@pytest.mark.asyncio
async def test_external_api_call():
    """Mock de llamada externa."""
    with patch("services.http_client.get") as mock_get:
        mock_get.return_value = AsyncMock(
            json=AsyncMock(return_value={"data": "mocked"})
        )
        
        result = await fetch_external_data()
        
        assert result["data"] == "mocked"
        mock_get.assert_called_once()


def test_database_interaction(mocker):
    """Mock con pytest-mock."""
    mock_db = mocker.patch("services.database.query")
    mock_db.return_value = [{"id": 1, "name": "Test"}]
    
    result = get_all_users()
    
    assert len(result) == 1
    mock_db.assert_called_once()
```

---

## pytest.ini

```ini
[pytest]
asyncio_mode = auto
addopts = -v --tb=short --strict-markers
testpaths = tests
markers =
    slow: marks tests as slow
    integration: marks tests as integration tests
filterwarnings =
    ignore::DeprecationWarning
```

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - Testing FastAPI
- [[TDD - Test Driven Development]] - Metodología
- [[Mock and Patch]] - Técnicas de mocking
- [[Software Engineering]] - Índice principal

---

*"Pytest: Simple powerful testing with Python."*
