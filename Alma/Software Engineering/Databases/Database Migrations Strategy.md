# Database Migrations Strategy 🔄

> Estrategias para migraciones de base de datos seguras.

---

## Zero-Downtime Migrations

| Paso | Descripción |
|------|-------------|
| 1 | Add new column (nullable) |
| 2 | Deploy code that writes to both |
| 3 | Backfill existing data |
| 4 | Deploy code that reads from new |
| 5 | Drop old column |

---

## Alembic (SQLAlchemy)

```python
# alembic revision --autogenerate -m "add users table"

def upgrade():
    op.create_table('users',
        sa.Column('id', sa.Integer, primary_key=True),
        sa.Column('email', sa.String(255), unique=True),
        sa.Column('name', sa.String(100)),
    )
    op.create_index('ix_users_email', 'users', ['email'])

def downgrade():
    op.drop_table('users')
```

---

## Best Practices

| ✅ Hacer | ❌ No hacer |
|---------|-----------|
| Migraciones idempotentes | DROP sin verificar |
| Backward compatible | Rename column directo |
| Test en staging | Deploy a prod directo |
| Backup antes de migrar | Migrar sin backup |

---

## Conceptos Relacionados

- [[Django Migrations Advanced]] - Django migrations
- [[PostgreSQL Advanced]] - PostgreSQL
- [[Flask SQLAlchemy]] - SQLAlchemy

---

*"The best migration is the one that doesn't break production."*
