# Lazy Evaluation Patterns 🦥

> Procesar datos bajo demanda para minimizar uso de memoria.

---

## Generators vs Lists

```python
# ❌ Eager: carga todo en memoria
def get_all_users_eager():
    users = []
    for row in db.execute("SELECT * FROM users"):
        users.append(User(**row))
    return users  # 1M users = 1GB+ en RAM

# ✅ Lazy: procesa uno a uno
def get_all_users_lazy():
    for row in db.execute("SELECT * FROM users"):
        yield User(**row)  # 1 user a la vez en RAM
```

---

## Generator Expressions

```python
# ❌ List comprehension (eager)
squares = [x**2 for x in range(10_000_000)]  # ~80MB

# ✅ Generator expression (lazy)
squares = (x**2 for x in range(10_000_000))  # ~120 bytes
```

---

## Lazy File Processing

```python
def process_large_file(filepath):
    """Procesar archivo línea por línea."""
    with open(filepath) as f:
        for line in f:  # Lazy: una línea a la vez
            yield transform(line.strip())

# Pipeline lazy
results = (
    parse(line)
    for line in process_large_file("data.csv")
    if is_valid(line)
)

for result in results:
    save(result)
```

---

## itertools (Lazy stdlib)

```python
import itertools

# Lazy chain
combined = itertools.chain(source1(), source2(), source3())

# Lazy filter
filtered = itertools.filterfalse(lambda x: x < 0, data_stream())

# Lazy batch
def batched(iterable, n):
    it = iter(iterable)
    while batch := list(itertools.islice(it, n)):
        yield batch

# Procesar en lotes de 1000
for batch in batched(huge_dataset(), 1000):
    bulk_insert(batch)
```

---

## Lazy Properties

```python
class Report:
    def __init__(self, data_path):
        self._data_path = data_path
        self._data = None
    
    @property
    def data(self):
        """Carga datos solo cuando se acceden."""
        if self._data is None:
            self._data = load_expensive_data(self._data_path)
        return self._data

# Python 3.8+: functools.cached_property
from functools import cached_property

class Report:
    @cached_property
    def data(self):
        return load_expensive_data(self._data_path)
```

---

## Conceptos Relacionados

- [[Generator Pipelines]] - Pipelines
- [[Python Slots Optimization]] - Memoria
- [[Memory Profiling with Memray]] - Profiling

---

*"Don't compute what you don't need. Don't store what you won't use."*
