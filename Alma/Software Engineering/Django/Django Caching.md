# Django Caching 🗄️

> Estrategias de caching en Django para mejorar rendimiento.

---

## Backends

```python
# settings.py
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.redis.RedisCache',
        'LOCATION': 'redis://127.0.0.1:6379',
        'TIMEOUT': 300,
        'OPTIONS': {
            'db': '1',
        }
    }
}
```

---

## Low-Level Cache API

```python
from django.core.cache import cache

# Set/Get
cache.set('my_key', 'my_value', timeout=300)
value = cache.get('my_key')
value = cache.get('missing', 'default_value')

# Get or Set
def get_expensive_data():
    return expensive_query()

data = cache.get_or_set('expensive', get_expensive_data, 600)

# Delete
cache.delete('my_key')

# Increment
cache.set('counter', 0)
cache.incr('counter')
```

---

## View Caching

```python
from django.views.decorators.cache import cache_page

@cache_page(60 * 15)  # Cache 15 minutos
def products_list(request):
    products = Product.objects.all()
    return render(request, 'products.html', {'products': products})

# Template fragment caching
{% load cache %}
{% cache 500 sidebar request.user.username %}
    ... expensive template fragment ...
{% endcache %}
```

---

## QuerySet Caching Pattern

```python
def get_popular_books():
    """Cache results de query pesada."""
    cache_key = 'popular_books_v1'
    books = cache.get(cache_key)
    if books is None:
        books = list(
            Book.objects.annotate(num_sales=Count('sales'))
            .order_by('-num_sales')[:20]
        )
        cache.set(cache_key, books, 3600)
    return books

# Invalidar cuando cambian datos
@receiver(post_save, sender=Sale)
def invalidate_popular_cache(sender, **kwargs):
    cache.delete('popular_books_v1')
```

---

## Conceptos Relacionados

- [[Django ORM Deep Dive]] - QuerySets
- [[Django Middleware]] - Cache middleware
- [[Caching Strategies]] - Estrategias generales
- [[Redis Data Structures]] - Redis

---

*"The right cache strategy can turn 500ms into 5ms."*
