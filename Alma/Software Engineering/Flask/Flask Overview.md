# Flask Overview 🌶️

> Microframework web ligero y flexible.

---

## App Básica

```python
# app.py
from flask import Flask, jsonify, request

app = Flask(__name__)


@app.route('/')
def index():
    return jsonify({"message": "Hello Flask"})


@app.route('/users', methods=['GET', 'POST'])
def users():
    if request.method == 'POST':
        data = request.json
        return jsonify(data), 201
    return jsonify([{"id": 1, "name": "User"}])


if __name__ == '__main__':
    app.run(debug=True)
```

---

## Blueprints

```python
# blueprints/api.py
from flask import Blueprint, jsonify

api = Blueprint('api', __name__, url_prefix='/api')


@api.route('/health')
def health():
    return jsonify({"status": "healthy"})


# app.py
from flask import Flask
from blueprints.api import api

app = Flask(__name__)
app.register_blueprint(api)
```

---

## Extensiones

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate
from flask_cors import CORS

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///app.db'

db = SQLAlchemy(app)
migrate = Migrate(app, db)
CORS(app)
```

---

## Conceptos Relacionados

- [[Flask Blueprints]] - Modularización
- [[Flask SQLAlchemy]] - ORM
- [[FastAPI Zero to Hero]] - Alternativa async
- [[Software Engineering]] - Índice

---

*"Web development, one drop at a time."*
