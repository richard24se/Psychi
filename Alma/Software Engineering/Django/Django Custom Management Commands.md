# Django Custom Management Commands 🔧

> Crear comandos CLI personalizados para Django.

---

## Estructura

```
myapp/
└── management/
    └── commands/
        ├── __init__.py
        └── seed_data.py
```

---

## Comando Básico

```python
# myapp/management/commands/seed_data.py
from django.core.management.base import BaseCommand
import logging

logger = logging.getLogger(__name__)

class Command(BaseCommand):
    help = 'Seed database with initial data'

    def add_arguments(self, parser):
        parser.add_argument('--count', type=int, default=100)
        parser.add_argument('--clear', action='store_true')

    def handle(self, *args, **options):
        count = options['count']
        
        if options['clear']:
            Book.objects.all().delete()
            self.stdout.write(self.style.WARNING('Cleared all books'))
        
        books = [
            Book(title=f"Book {i}", price=i * 9.99)
            for i in range(count)
        ]
        Book.objects.bulk_create(books)
        
        self.stdout.write(
            self.style.SUCCESS(f'Created {count} books')
        )
        logger.info("Seeded %d books", count)
```

```bash
python manage.py seed_data --count 500
python manage.py seed_data --clear --count 100
```

---

## Comando con Progress

```python
class Command(BaseCommand):
    def handle(self, *args, **options):
        items = list(range(1000))
        total = len(items)
        
        for i, item in enumerate(items, 1):
            process(item)
            if i % 100 == 0:
                self.stdout.write(f'Processed {i}/{total}...')
        
        self.stdout.write(self.style.SUCCESS('Done!'))
```

---

## Conceptos Relacionados

- [[Django ORM Deep Dive]] - ORM en commands
- [[Django Celery Integration]] - Tasks vs commands
- [[Go CLI Applications]] - CLI en Go

---

*"Management commands: Django's built-in task runner."*
