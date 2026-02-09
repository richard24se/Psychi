# Alembic Migrations 🔄

> Migraciones de base de datos para SQLAlchemy.

---

## Setup

```bash
pip install alembic
alembic init alembic
```

```python
# alembic/env.py
from models import Base
target_metadata = Base.metadata
```

---

## Crear Migración

```bash
# Autogenerar desde modelos
alembic revision --autogenerate -m "add users table"

# Manual
alembic revision -m "custom migration"
```

---

## Script de Migración

```python
# alembic/versions/001_add_users.py
"""add users table"""
from alembic import op
import sqlalchemy as sa

revision = '001'
down_revision = None


def upgrade():
    op.create_table(
        'users',
        sa.Column('id', sa.Integer, primary_key=True),
        sa.Column('email', sa.String(255), unique=True),
        sa.Column('name', sa.String(100)),
        sa.Column('created_at', sa.DateTime, server_default=sa.func.now()),
    )
    op.create_index('ix_users_email', 'users', ['email'])


def downgrade():
    op.drop_index('ix_users_email')
    op.drop_table('users')
```

---

## Comandos

```bash
alembic upgrade head      # Aplicar todas
alembic downgrade -1      # Revertir última
alembic history           # Ver historial
alembic current           # Ver versión actual
```

---

## Conceptos Relacionados

- [[SQLAlchemy Async]] - ORM
- [[PostgreSQL Advanced]] - BD
- [[Django Migrations]] - Alternativa Django
- [[Software Engineering]] - Índice

---

*"Database migrations made manageable."*
