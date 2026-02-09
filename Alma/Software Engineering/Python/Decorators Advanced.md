# Decorators Advanced 🎀

> Modificar funciones y clases dinámicamente.

---

## Con Parámetros

```python
import functools
import logging

logger = logging.getLogger(__name__)


def retry(max_attempts: int = 3, exceptions: tuple = (Exception,)):
    """Decorator con parámetros."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except exceptions as e:
                    if attempt == max_attempts - 1:
                        raise
                    logger.warning(f"Retry {attempt + 1}: {e}")
        return wrapper
    return decorator


@retry(max_attempts=5, exceptions=(ConnectionError,))
def fetch_data():
    return requests.get(url).json()
```

---

## Class Decorator

```python
def singleton(cls):
    """Convierte clase en singleton."""
    instances = {}
    
    @functools.wraps(cls)
    def get_instance(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    
    return get_instance


@singleton
class Database:
    def __init__(self, url: str):
        self.url = url
```

---

## Stacking

```python
@log_calls
@timer
@retry(max_attempts=3)
def process():
    pass

# Equivale a:
# process = log_calls(timer(retry(max_attempts=3)(process)))
```

---

## Conceptos Relacionados

- [[Decorator Pattern]] - Patrón de diseño
- [[Metaclasses]] - Metaprogramación
- [[Software Engineering]] - Índice

---

*"Wrap functions to extend behavior."*
