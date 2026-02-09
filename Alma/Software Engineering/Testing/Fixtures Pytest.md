# Fixtures Pytest 🔧

> Configurar y limpiar tests.

---

## Básico

```python
import pytest


@pytest.fixture
def user():
    return {"id": "1", "name": "John"}


def test_user_name(user):
    assert user["name"] == "John"
```

---

## Setup / Teardown

```python
@pytest.fixture
def database():
    # Setup
    db = Database()
    db.connect()
    
    yield db  # Test runs here
    
    # Teardown
    db.disconnect()


def test_db_query(database):
    result = database.query("SELECT 1")
    assert result is not None
```

---

## Scopes

```python
@pytest.fixture(scope="session")
def app():
    """Una vez por sesión de tests."""
    return create_app()


@pytest.fixture(scope="module")
def client(app):
    """Una vez por módulo."""
    return TestClient(app)


@pytest.fixture(scope="function")
def clean_db(database):
    """Cada test (default)."""
    yield database
    database.rollback()
```

---

## Parametrize

```python
@pytest.fixture(params=["sqlite", "postgresql"])
def database(request):
    if request.param == "sqlite":
        return SQLiteDB()
    return PostgresDB()


def test_works_with_both(database):
    # Runs twice, once per DB
    assert database.health_check()
```

---

## conftest.py

```python
# tests/conftest.py - Compartido
import pytest


@pytest.fixture(scope="session")
def app():
    return create_app()


@pytest.fixture
def auth_client(client):
    token = get_test_token()
    client.headers["Authorization"] = f"Bearer {token}"
    return client
```

---

## Conceptos Relacionados

- [[Pytest Advanced]] - Pytest
- [[Mock and Patch]] - Mocking
- [[TDD - Test Driven Development]] - TDD
- [[Software Engineering]] - Índice

---

*"Setup once, test many."*
