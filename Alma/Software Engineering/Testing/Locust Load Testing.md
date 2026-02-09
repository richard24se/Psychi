# Locust Load Testing 🦗

> Load testing escrito en Python.

---

## Instalación

```bash
pip install locust
```

---

## Locustfile

```python
# locustfile.py
from locust import HttpUser, task, between


class WebUser(HttpUser):
    wait_time = between(1, 3)  # Espera entre requests
    
    @task(3)  # Peso 3
    def get_homepage(self):
        self.client.get("/")
    
    @task(1)  # Peso 1
    def get_api(self):
        self.client.get("/api/users")
    
    @task
    def post_data(self):
        self.client.post("/api/items", json={
            "name": "Test Item",
            "price": 99.99
        })
    
    def on_start(self):
        """Ejecuta al inicio de cada usuario."""
        self.client.post("/login", json={
            "username": "test",
            "password": "password"
        })
```

---

## Ejecutar

```bash
# Web UI
locust -f locustfile.py --host=http://localhost:8000

# Headless
locust -f locustfile.py --host=http://localhost:8000 \
    --headless -u 100 -r 10 -t 60s
```

---

## Custom Events

```python
from locust import events
import time


@events.request.add_listener
def on_request(request_type, name, response_time, response_length, **kwargs):
    if response_time > 1000:
        print(f"Slow request: {name} - {response_time}ms")
```

---

## Conceptos Relacionados

- [[Load Testing]] - Conceptos
- [[k6]] - Alternativa JS
- [[Performance Testing]] - Performance
- [[Software Engineering]] - Índice

---

*"Swarm your application with users."*
