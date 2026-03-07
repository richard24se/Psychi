# Pytest Advanced 🧪

> Testing avanzado con Pytest: fixtures, parametrize, mocking.

---

## Fixtures

```python
import pytest

@pytest.fixture
def db_session():
    session = create_session()
    yield session
    session.rollback()
    session.close()

@pytest.fixture
def sample_user(db_session):
    user = User(name="Richard", email="r@test.com")
    db_session.add(user)
    db_session.commit()
    return user
```

---

## Parametrize

```python
@pytest.mark.parametrize("input,expected", [
    ("hello", "HELLO"),
    ("world", "WORLD"),
    ("", ""),
    ("123", "123"),
])
def test_upper(input, expected):
    assert input.upper() == expected
```

---

## Mocking

```python
from unittest.mock import patch, MagicMock

@patch('services.email.send_email')
def test_registration_sends_email(mock_send):
    register_user("Richard", "r@test.com")
    mock_send.assert_called_once_with("r@test.com", subject="Welcome!")

@patch('services.api.requests.get')
def test_api_call(mock_get):
    mock_get.return_value = MagicMock(status_code=200, json=lambda: {"data": "test"})
    result = fetch_data()
    assert result == {"data": "test"}
```

---

## Conceptos Relacionados

- [[Django Testing]] - Django tests
- [[React Testing]] - Frontend tests
- [[Go Testing]] - Go tests

---

*"If it's not tested, it's broken."*
