# Flask Application Factory 🏭

> Patrón de factory para crear aplicaciones Flask escalables.

---

## Application Factory

```python
# app/__init__.py
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate
import logging

db = SQLAlchemy()
migrate = Migrate()

def create_app(config_name='default'):
    """Application factory."""
    app = Flask(__name__)
    app.config.from_object(config[config_name])
    
    # Inicializar extensiones
    db.init_app(app)
    migrate.init_app(app, db)
    
    # Registrar blueprints
    from app.auth import auth_bp
    app.register_blueprint(auth_bp, url_prefix='/auth')
    
    from app.api import api_bp
    app.register_blueprint(api_bp, url_prefix='/api/v1')
    
    # Logging
    logging.basicConfig(level=logging.INFO)
    app.logger.info('App created with config: %s', config_name)
    
    return app
```

---

## Config

```python
# config.py
import os

class Config:
    SECRET_KEY = os.environ.get('SECRET_KEY', 'dev-secret')
    SQLALCHEMY_TRACK_MODIFICATIONS = False

class DevelopmentConfig(Config):
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = 'sqlite:///dev.db'

class ProductionConfig(Config):
    SQLALCHEMY_DATABASE_URI = os.environ['DATABASE_URL']

class TestingConfig(Config):
    TESTING = True
    SQLALCHEMY_DATABASE_URI = 'sqlite:///:memory:'

config = {
    'development': DevelopmentConfig,
    'production': ProductionConfig,
    'testing': TestingConfig,
    'default': DevelopmentConfig,
}
```

---

## Estructura del Proyecto

```
myapp/
├── app/
│   ├── __init__.py      # create_app factory
│   ├── models.py        # SQLAlchemy models
│   ├── auth/
│   │   ├── __init__.py  # Blueprint
│   │   └── routes.py
│   ├── api/
│   │   ├── __init__.py
│   │   └── routes.py
│   └── templates/
├── config.py
├── run.py
└── tests/
```

---

## Entry Point

```python
# run.py
import os
from app import create_app

app = create_app(os.environ.get('FLASK_CONFIG', 'default'))

if __name__ == '__main__':
    app.run()
```

---

## Conceptos Relacionados

- [[Flask Blueprints]] - Blueprints
- [[Flask SQLAlchemy]] - Base de datos
- [[Flask Testing]] - Testing con factory
- [[Flask vs FastAPI]] - Comparación

---

*"The factory pattern makes Flask apps testable and modular."*
