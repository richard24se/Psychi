# Flask vs FastAPI ⚔️

> Comparación entre Flask y FastAPI para elegir el framework correcto.

---

## Comparación

| Feature | Flask | FastAPI |
|---------|-------|---------|
| **Async** | Con extensiones | ✅ Nativo |
| **Tipo hints** | Opcional | ✅ Obligatorio |
| **OpenAPI docs** | Manual/ext | ✅ Auto-generado |
| **Validación** | Marshmallow/WTForms | ✅ Pydantic built-in |
| **Performance** | ~2K req/s | ~10K req/s |
| **Madurez** | 2010, muy maduro | 2018, creciendo rápido |
| **Ecosistema** | Enorme | Grande y creciendo |
| **Admin** | Flask-Admin | No built-in |
| **Templates** | Jinja2 built-in | Jinja2 (API-first) |
| **Learning curve** | Baja | Baja-Media |

---

## Mismo Endpoint

```python
# Flask
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/users', methods=['POST'])
def create_user():
    data = request.get_json()
    # Validación manual
    if not data.get('name'):
        return jsonify({'error': 'name required'}), 400
    user = save_user(data)
    return jsonify(user), 201
```

```python
# FastAPI
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class UserCreate(BaseModel):
    name: str
    email: str

@app.post('/users', status_code=201)
async def create_user(user: UserCreate):
    # Validación automática por Pydantic
    saved = await save_user(user.dict())
    return saved
```

---

## Cuándo Usar Cada Uno

| Escenario | Usar |
|-----------|------|
| API moderna con async | **FastAPI** |
| App con templates/frontend | **Flask** |
| Proyecto legacy/existente | **Flask** |
| Microservicios API-first | **FastAPI** |
| Necesita admin panel | **Flask** o **Django** |
| AI/ML API server | **FastAPI** |
| Prototipo rápido | Ambos |

---

## Conceptos Relacionados

- [[Flask Application Factory]] - Flask
- [[FastAPI Zero to Hero]] - FastAPI
- [[Django REST Framework]] - Django
- [[Go HTTP Server]] - Go alternativa

---

*"Flask for flexibility, FastAPI for speed and type safety."*
