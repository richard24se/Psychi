# Flask SQLAlchemy 🗄️

> Integración de SQLAlchemy con Flask.

---

## Setup

```python
from flask_sqlalchemy import SQLAlchemy
from datetime import datetime

db = SQLAlchemy()

class User(db.Model):
    __tablename__ = 'users'
    
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)
    email = db.Column(db.String(120), unique=True, nullable=False)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    posts = db.relationship('Post', backref='author', lazy='dynamic')
    
    def to_dict(self):
        return {
            'id': self.id,
            'username': self.username,
            'email': self.email,
        }

class Post(db.Model):
    __tablename__ = 'posts'
    
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(200), nullable=False)
    body = db.Column(db.Text)
    user_id = db.Column(db.Integer, db.ForeignKey('users.id'), nullable=False)
```

---

## CRUD Operations

```python
# Create
user = User(username='richard', email='richard@example.com')
db.session.add(user)
db.session.commit()

# Read
user = User.query.get(1)
users = User.query.filter_by(username='richard').first()
all_users = User.query.order_by(User.created_at.desc()).all()

# Update
user.email = 'new@example.com'
db.session.commit()

# Delete
db.session.delete(user)
db.session.commit()

# Pagination
page = User.query.paginate(page=1, per_page=20, error_out=False)
users = page.items
total = page.total
```

---

## Conceptos Relacionados

- [[Flask Application Factory]] - Factory con SQLAlchemy
- [[Flask Testing]] - Testing con DB
- [[Django ORM Deep Dive]] - Django ORM alternativa
- [[Alembic Migrations]] - Migraciones

---

*"Flask-SQLAlchemy: the power of SQLAlchemy, the simplicity of Flask."*
