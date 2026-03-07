# Django QuerySet Optimization ⚡

> Optimizar queries para eliminar N+1 y reducir latencia.

---

## select_related vs prefetch_related

```python
# select_related: JOIN en SQL (FK, OneToOne)
books = Book.objects.select_related('author', 'publisher')
# 1 query con JOINs

# prefetch_related: query separada + merge (M2M, reverse FK)
authors = Author.objects.prefetch_related('books')
# 2 queries: SELECT authors + SELECT books WHERE author_id IN (...)

# Combinar ambos
books = (
    Book.objects
    .select_related('author')
    .prefetch_related('tags', 'reviews')
)
```

---

## only() y defer()

```python
# Solo cargar campos específicos
books = Book.objects.only('title', 'price')

# Diferir campos pesados
books = Book.objects.defer('description', 'full_text')

# values() para dicts (más ligero que Model instances)
books = Book.objects.values('title', 'price')

# values_list() para tuplas
prices = Book.objects.values_list('price', flat=True)
```

---

## Bulk Operations

```python
# Bulk create (1 query en lugar de N)
books = [Book(title=f"Book {i}", price=i*10) for i in range(1000)]
Book.objects.bulk_create(books, batch_size=500)

# Bulk update
books = Book.objects.filter(price__lt=10)
for book in books:
    book.price = 10
Book.objects.bulk_update(books, ['price'], batch_size=500)

# Update directo (sin cargar objects)
Book.objects.filter(author__name="Old").update(price=F('price') * 0.9)
```

---

## Debugging Queries

```python
from django.db import connection, reset_queries
import logging

# Ver queries ejecutadas
reset_queries()
list(Book.objects.all())
print(connection.queries)

# django-debug-toolbar (dev)
INSTALLED_APPS += ['debug_toolbar']

# Logging SQL
LOGGING = {
    'loggers': {
        'django.db.backends': {
            'level': 'DEBUG',
        },
    },
}
```

---

## Conceptos Relacionados

- [[Django ORM Deep Dive]] - ORM
- [[Database Indexing]] - Índices
- [[Query Optimization]] - SQL optimization

---

*"The fastest query is the one you don't make."*
