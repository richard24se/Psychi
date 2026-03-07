# Django Migrations Advanced 🔄

> Migraciones avanzadas: data migrations, squash, y estrategias.

---

## Comandos

```bash
python manage.py makemigrations          # Crear migración
python manage.py migrate                 # Ejecutar
python manage.py showmigrations          # Ver estado
python manage.py sqlmigrate app 0001     # Ver SQL
python manage.py migrate app 0001        # Rollback a específica
python manage.py squashmigrations app 0001 0010  # Squash
```

---

## Data Migration

```python
from django.db import migrations

def populate_slugs(apps, schema_editor):
    """Migración de datos: generar slugs."""
    Book = apps.get_model('myapp', 'Book')
    for book in Book.objects.all():
        book.slug = slugify(book.title)
        book.save(update_fields=['slug'])

def reverse_slugs(apps, schema_editor):
    pass

class Migration(migrations.Migration):
    dependencies = [('myapp', '0005_book_slug')]
    operations = [
        migrations.RunPython(populate_slugs, reverse_slugs),
    ]
```

---

## Zero-Downtime Migration

```python
# Paso 1: Agregar campo nullable
migrations.AddField('Book', 'new_field', models.CharField(null=True, max_length=100))

# Paso 2: Migración de datos
migrations.RunPython(copy_data_to_new_field)

# Paso 3: Hacer NOT NULL
migrations.AlterField('Book', 'new_field', models.CharField(max_length=100))

# Paso 4: Eliminar campo viejo (siguiente deploy)
migrations.RemoveField('Book', 'old_field')
```

> [!WARNING]
> Nunca renombrar campos en producción en un solo paso. Usar el patrón de 4 pasos.

---

## Conceptos Relacionados

- [[Django ORM Deep Dive]] - ORM
- [[Alembic Migrations]] - Alternativa SQLAlchemy
- [[Database Transactions ACID]] - Transacciones

---

*"Migrations: version control for your database."*
