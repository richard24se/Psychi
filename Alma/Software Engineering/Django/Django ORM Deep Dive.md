# Django ORM Deep Dive 🎻

> Domina el ORM de Django: queries, relaciones, y optimización.

---

## Models

```python
from django.db import models

class Author(models.Model):
    name = models.CharField(max_length=200)
    email = models.EmailField(unique=True)
    bio = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['name']
        indexes = [models.Index(fields=['email'])]

    def __str__(self):
        return self.name

class Book(models.Model):
    title = models.CharField(max_length=300)
    author = models.ForeignKey(Author, on_delete=models.CASCADE, related_name='books')
    price = models.DecimalField(max_digits=10, decimal_places=2)
    published = models.DateField()
    tags = models.ManyToManyField('Tag', blank=True)

class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)
```

---

## QuerySets

```python
# Lazy - no ejecuta query hasta que se evalúa
books = Book.objects.filter(price__lt=30)

# Chaining
expensive_recent = (
    Book.objects
    .filter(price__gt=50)
    .filter(published__year__gte=2024)
    .exclude(author__name="Anónimo")
    .order_by('-published')
)

# Lookups
Book.objects.filter(title__icontains="python")
Book.objects.filter(price__range=(10, 50))
Book.objects.filter(author__name__startswith="R")
Book.objects.filter(published__year=2025)
```

---

## N+1 Problem y Solución

```python
# ❌ N+1: 1 query por cada book.author
for book in Book.objects.all():
    print(book.author.name)  # Query por cada iteración!

# ✅ select_related (FK y OneToOne)
for book in Book.objects.select_related('author'):
    print(book.author.name)  # 1 solo JOIN query

# ✅ prefetch_related (ManyToMany y reverse FK)
for author in Author.objects.prefetch_related('books'):
    print(author.books.all())  # 2 queries total
```

---

## Aggregation

```python
from django.db.models import Avg, Count, Sum, Max, Min, Q, F

# Aggregar
Book.objects.aggregate(
    avg_price=Avg('price'),
    total_books=Count('id'),
    max_price=Max('price'),
)

# Annotate (agregar campo calculado)
authors = Author.objects.annotate(
    book_count=Count('books'),
    avg_price=Avg('books__price'),
).filter(book_count__gt=5)

# F expressions (referencia a campos)
Book.objects.filter(price__gt=F('author__avg_price'))
Book.objects.update(price=F('price') * 1.1)  # +10% a todos

# Q objects (OR queries)
Book.objects.filter(Q(price__lt=10) | Q(title__icontains="free"))
```

---

## Raw SQL

```python
# Raw queries
books = Book.objects.raw('SELECT * FROM myapp_book WHERE price < %s', [30])

# Cursor directo
from django.db import connection
with connection.cursor() as cursor:
    cursor.execute("SELECT COUNT(*) FROM myapp_book")
    count = cursor.fetchone()[0]
```

---

## Conceptos Relacionados

- [[Django QuerySet Optimization]] - Optimización
- [[Django Migrations Advanced]] - Migraciones
- [[Django Testing]] - Testing ORM
- [[Django REST Framework]] - API serialization

---

*"The ORM is not an excuse to ignore SQL."*
