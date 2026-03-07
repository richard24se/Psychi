# Flask Authentication 🔐

> Autenticación JWT y session-based en Flask.

---

## JWT con flask-jwt-extended

```python
from flask_jwt_extended import JWTManager, create_access_token, jwt_required, get_jwt_identity

app.config['JWT_SECRET_KEY'] = os.environ['JWT_SECRET']
app.config['JWT_ACCESS_TOKEN_EXPIRES'] = timedelta(hours=1)
jwt = JWTManager(app)

@app.route('/login', methods=['POST'])
def login():
    data = request.get_json()
    user = User.query.filter_by(email=data['email']).first()
    if not user or not user.check_password(data['password']):
        return jsonify({'error': 'Invalid credentials'}), 401
    
    token = create_access_token(identity=user.id, additional_claims={'role': user.role})
    return jsonify({'access_token': token})

@app.route('/protected')
@jwt_required()
def protected():
    user_id = get_jwt_identity()
    return jsonify({'user_id': user_id})
```

---

## Password Hashing

```python
from werkzeug.security import generate_password_hash, check_password_hash

class User(db.Model):
    password_hash = db.Column(db.String(256))
    
    def set_password(self, password):
        self.password_hash = generate_password_hash(password)
    
    def check_password(self, password):
        return check_password_hash(self.password_hash, password)
```

---

## Role-Based Auth

```python
from functools import wraps

def role_required(role):
    def decorator(f):
        @wraps(f)
        @jwt_required()
        def wrapper(*args, **kwargs):
            claims = get_jwt()
            if claims.get('role') != role:
                return jsonify({'error': 'Forbidden'}), 403
            return f(*args, **kwargs)
        return wrapper
    return decorator

@app.route('/admin')
@role_required('admin')
def admin_panel():
    return jsonify({'message': 'Admin access granted'})
```

---

## Conceptos Relacionados

- [[Flask Application Factory]] - Factory
- [[Flask RESTful APIs]] - APIs
- [[JWT Best Practices]] - JWT
- [[OAuth2 Deep Dive]] - OAuth2

---

*"Authentication is not optional."*
