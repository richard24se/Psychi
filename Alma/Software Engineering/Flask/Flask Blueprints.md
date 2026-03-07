# Flask Blueprints 🧩

> Modularizar aplicaciones Flask con Blueprints.

---

## Crear Blueprint

```python
# app/auth/__init__.py
from flask import Blueprint

auth_bp = Blueprint('auth', __name__, template_folder='templates')

from app.auth import routes  # Import routes after creating blueprint

# app/auth/routes.py
from flask import request, jsonify
from app.auth import auth_bp

@auth_bp.route('/login', methods=['POST'])
def login():
    data = request.get_json()
    user = authenticate(data['email'], data['password'])
    if not user:
        return jsonify({'error': 'Invalid credentials'}), 401
    token = generate_token(user)
    return jsonify({'token': token})

@auth_bp.route('/register', methods=['POST'])
def register():
    data = request.get_json()
    user = create_user(data)
    return jsonify({'id': user.id}), 201
```

---

## Registrar en Factory

```python
def create_app():
    app = Flask(__name__)
    
    from app.auth import auth_bp
    from app.api import api_bp
    from app.admin import admin_bp
    
    app.register_blueprint(auth_bp, url_prefix='/auth')
    app.register_blueprint(api_bp, url_prefix='/api/v1')
    app.register_blueprint(admin_bp, url_prefix='/admin')
    
    return app
```

---

## Blueprint con Error Handlers

```python
@api_bp.errorhandler(404)
def not_found(error):
    return jsonify({'error': 'Resource not found'}), 404

@api_bp.errorhandler(500)
def server_error(error):
    return jsonify({'error': 'Internal server error'}), 500

@api_bp.before_request
def check_auth():
    if not request.headers.get('Authorization'):
        return jsonify({'error': 'Unauthorized'}), 401
```

---

## Conceptos Relacionados

- [[Flask Application Factory]] - Factory
- [[Flask RESTful APIs]] - REST APIs
- [[Flask Middleware]] - Middleware

---

*"Blueprints: Flask's answer to modular architecture."*
