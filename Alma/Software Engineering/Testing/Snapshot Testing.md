# Snapshot Testing 📷

> Capturar y comparar outputs.

---

## syrupy

```bash
pip install syrupy
```

```python
def test_user_serialization(snapshot):
    user = User(id="1", name="John", email="john@e.com")
    
    # Primera vez: crea snapshot
    # Subsecuentes: compara con snapshot
    assert user.dict() == snapshot


def test_api_response(snapshot, client):
    response = client.get("/users/1")
    
    assert response.json() == snapshot
```

---

## Actualizar Snapshots

```bash
# Actualizar todos
pytest --snapshot-update

# Solo tests fallidos
pytest --snapshot-update-failing
```

---

## Snapshot Files

```
tests/
├── __snapshots__/
│   └── test_user/
│       └── test_user_serialization.ambr
└── test_user.py
```

---

## Custom Serializer

```python
from syrupy.extensions.json import JSONSnapshotExtension


@pytest.fixture
def snapshot(snapshot):
    return snapshot.use_extension(JSONSnapshotExtension)


def test_json_snapshot(snapshot):
    data = {"complex": "structure"}
    assert data == snapshot
```

---

## Cuándo Usar

| ✅ Bueno para | ❌ No para |
|--------------|----------|
| API responses | Random data |
| Serialization | Timestamps |
| Complex objects | File paths |

---

## Conceptos Relacionados

- [[Pytest Advanced]] - Testing
- [[Fixtures Pytest]] - Fixtures
- [[Integration Testing]] - Integration
- [[Software Engineering]] - Índice

---

*"Capture once, verify always."*
