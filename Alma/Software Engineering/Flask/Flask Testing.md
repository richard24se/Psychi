# Flask Testing 🧪

> Testing de aplicaciones Flask con pytest.

---

## Fixtures

```python
import pytest
from app import create_app, db

@pytest.fixture
def app():
    app = create_app('testing')
    with app.app_context():
        db.create_all()
        yield app
        db.drop_all()

@pytest.fixture
def client(app):
    return app.test_client()

@pytest.fixture
def auth_client(client):
    client.post('/auth/register', json={
        'username': 'test', 'email': 'test@test.com', 'password': 'pass123'
    })
    resp = client.post('/auth/login', json={
        'email': 'test@test.com', 'password': 'pass123'
    })
    token = resp.json['token']
    client.environ_base['HTTP_AUTHORIZATION'] = f'Bearer {token}'
    return client
```

---

## Tests

```python
def test_health(client):
    response = client.get('/health')
    assert response.status_code == 200
    assert response.json['status'] == 'ok'

def test_create_book(auth_client):
    response = auth_client.post('/api/v1/books', json={
        'title': 'Test Book', 'price': 29.99
    })
    assert response.status_code == 201
    assert response.json['title'] == 'Test Book'

def test_list_books(auth_client):
    auth_client.post('/api/v1/books', json={'title': 'Book 1', 'price': 10})
    auth_client.post('/api/v1/books', json={'title': 'Book 2', 'price': 20})
    
    response = auth_client.get('/api/v1/books')
    assert response.status_code == 200
    assert len(response.json) == 2

def test_unauthorized(client):
    response = client.get('/api/v1/books')
    assert response.status_code == 401
```

---

## Conceptos Relacionados

- [[Flask Application Factory]] - Factory pattern
- [[Flask SQLAlchemy]] - DB en tests
- [[Django Testing]] - Testing Django

---

*"Test with confidence using Flask's test client."*
