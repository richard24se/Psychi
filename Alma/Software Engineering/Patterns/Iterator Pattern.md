# Iterator Pattern 🔄

> Recorrer colecciones sin exponer estructura interna.

---

## Python Iterators

```python
class NumberRange:
    """Custom iterator for range."""
    
    def __init__(self, start: int, end: int):
        self.start = start
        self.end = end
        self.current = start
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.current >= self.end:
            raise StopIteration
        
        value = self.current
        self.current += 1
        return value


# Uso
for num in NumberRange(1, 5):
    print(num)  # 1, 2, 3, 4
```

---

## Generator (Pythonic)

```python
def number_range(start: int, end: int):
    """Generator es un iterator simplificado."""
    current = start
    while current < end:
        yield current
        current += 1


# Uso
for num in number_range(1, 5):
    print(num)
```

---

## Pagination Iterator

```python
class PaginatedIterator:
    """Iterar sobre API paginada."""
    
    def __init__(self, api_client, endpoint: str, page_size: int = 100):
        self.client = api_client
        self.endpoint = endpoint
        self.page_size = page_size
        self.page = 0
        self.buffer = []
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if not self.buffer:
            self.buffer = self._fetch_page()
            if not self.buffer:
                raise StopIteration
        
        return self.buffer.pop(0)
    
    def _fetch_page(self):
        self.page += 1
        return self.client.get(f"{self.endpoint}?page={self.page}")


# Uso transparente
for user in PaginatedIterator(api, "/users"):
    process(user)
```

---

## Conceptos Relacionados

- [[Generators Iterators]] - Python specific
- [[Composite Pattern]] - Collection
- [[State Pattern]] - State
- [[Software Engineering]] - Índice

---

*"One element at a time."*
