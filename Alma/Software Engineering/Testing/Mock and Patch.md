# Mock and Patch 🎭

> Simular dependencias en tests.

---

## unittest.mock

```python
from unittest.mock import Mock, MagicMock, patch, AsyncMock


# Mock básico
mock_db = Mock()
mock_db.get_user.return_value = {"id": 1, "name": "Test"}

result = mock_db.get_user(1)
mock_db.get_user.assert_called_once_with(1)


# MagicMock para métodos mágicos
mock_list = MagicMock()
mock_list.__len__.return_value = 5
len(mock_list)  # 5
```

---

## Patch

```python
# Patchear módulo
@patch("services.database.get_user")
def test_service(mock_get_user):
    mock_get_user.return_value = {"id": 1}
    
    result = my_service.fetch_user(1)
    
    assert result["id"] == 1
    mock_get_user.assert_called_once()


# Context manager
def test_with_context():
    with patch("requests.get") as mock_get:
        mock_get.return_value.json.return_value = {"data": "test"}
        
        result = fetch_data()
        
        assert result == {"data": "test"}
```

---

## AsyncMock

```python
@pytest.mark.asyncio
async def test_async_service():
    with patch("services.api.fetch", new_callable=AsyncMock) as mock:
        mock.return_value = {"status": "ok"}
        
        result = await my_async_service()
        
        assert result["status"] == "ok"
```

---

## pytest-mock

```python
def test_with_mocker(mocker):
    mock_api = mocker.patch("services.external_api.call")
    mock_api.return_value = {"success": True}
    
    result = process_request()
    
    mock_api.assert_called_once()
```

---

## Conceptos Relacionados

- [[Pytest Advanced]] - Framework
- [[Integration Testing]] - Tests integration
- [[TDD - Test Driven Development]] - Metodología
- [[Software Engineering]] - Índice

---

*"Isolate what you're testing."*
