# High-Performance Python 🚀

> Técnicas para maximizar el rendimiento de aplicaciones Python.

---

## Contenido

1. [Profiling](#profiling)
2. [Optimización de Memoria](#optimización-de-memoria)
3. [Algoritmos y Estructuras](#algoritmos-y-estructuras)
4. [Concurrencia](#concurrencia)
5. [Tips Prácticos](#tips-prácticos)

---

## Profiling

### cProfile

```python
# profiling.py
"""Profiling con cProfile."""
import cProfile
import pstats
from io import StringIO


def slow_function():
    total = 0
    for i in range(1000000):
        total += i ** 2
    return total


# Profiling básico
cProfile.run("slow_function()")


# Profiling detallado
def profile_function(func):
    """Decorator para profiling."""
    def wrapper(*args, **kwargs):
        profiler = cProfile.Profile()
        profiler.enable()
        
        result = func(*args, **kwargs)
        
        profiler.disable()
        
        # Formatear resultados
        stream = StringIO()
        stats = pstats.Stats(profiler, stream=stream)
        stats.sort_stats("cumulative")
        stats.print_stats(10)  # Top 10
        
        print(stream.getvalue())
        return result
    return wrapper


@profile_function
def my_function():
    # Tu código aquí
    pass
```

### Memory Profiling con memray

```bash
# Instalar
pip install memray

# Ejecutar
python -m memray run script.py

# Ver resultados
python -m memray flamegraph memray-*.bin
```

```python
# memory_tracking.py
"""Tracking manual de memoria."""
import tracemalloc


def track_memory():
    tracemalloc.start()
    
    # Tu código
    data = [i ** 2 for i in range(1000000)]
    
    current, peak = tracemalloc.get_traced_memory()
    print(f"Current: {current / 1024 / 1024:.1f} MB")
    print(f"Peak: {peak / 1024 / 1024:.1f} MB")
    
    tracemalloc.stop()
```

---

## Optimización de Memoria

### Generators vs Lists

```python
# generators.py
"""Generators para reducir memoria."""
import sys


# ❌ Lista: consume toda la memoria
def get_squares_list(n: int) -> list:
    return [i ** 2 for i in range(n)]


# ✅ Generator: consume memoria constante
def get_squares_gen(n: int):
    for i in range(n):
        yield i ** 2


# Comparar memoria
n = 10_000_000

# Lista: ~400 MB
data_list = get_squares_list(n)
print(f"List: {sys.getsizeof(data_list) / 1024 / 1024:.1f} MB")

# Generator: ~128 bytes
data_gen = get_squares_gen(n)
print(f"Generator: {sys.getsizeof(data_gen)} bytes")
```

### __slots__ para Objetos

```python
# slots.py
"""Reducir memoria con __slots__."""
import sys


# Sin slots: cada instancia tiene __dict__
class UserRegular:
    def __init__(self, name, email, age):
        self.name = name
        self.email = email
        self.age = age


# Con slots: sin __dict__, memoria fija
class UserSlots:
    __slots__ = ['name', 'email', 'age']
    
    def __init__(self, name, email, age):
        self.name = name
        self.email = email
        self.age = age


# Comparar
regular = UserRegular("John", "john@email.com", 30)
slots = UserSlots("John", "john@email.com", 30)

print(f"Regular: {sys.getsizeof(regular) + sys.getsizeof(regular.__dict__)} bytes")
print(f"Slots: {sys.getsizeof(slots)} bytes")
# Regular: ~400 bytes, Slots: ~56 bytes
```

---

## Algoritmos y Estructuras

### Elegir Estructura Correcta

```python
# structures.py
"""Elegir estructura de datos correcta."""

# Búsqueda por clave: dict O(1) vs list O(n)
users_list = [{"id": i, "name": f"User{i}"} for i in range(10000)]
users_dict = {i: f"User{i}" for i in range(10000)}

# list: 5000 comparaciones promedio
def find_in_list(user_id):
    for user in users_list:
        if user["id"] == user_id:
            return user

# dict: 1 lookup
def find_in_dict(user_id):
    return users_dict.get(user_id)


# Membership testing: set O(1) vs list O(n)
ids_list = list(range(10000))
ids_set = set(range(10000))

# 50x más rápido con set
5000 in ids_list  # O(n)
5000 in ids_set   # O(1)
```

### Evitar Copias Innecesarias

```python
# no_copy.py
"""Evitar copias innecesarias."""

# ❌ Crea copia
def process_bad(data: list) -> list:
    new_data = data.copy()  # Copia innecesaria
    return [x * 2 for x in new_data]


# ✅ Generator sin copia
def process_good(data: list):
    for x in data:
        yield x * 2


# ❌ Concatenación ineficiente
result = ""
for s in strings:
    result += s  # Crea nuevo string cada vez


# ✅ join eficiente
result = "".join(strings)
```

---

## Concurrencia

### Elegir el Modelo Correcto

```python
# concurrency_choice.py
"""Elegir modelo de concurrencia."""
import asyncio
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor


# I/O-bound: asyncio o threading
async def io_bound_async():
    """Para HTTP, DB, files - usar asyncio."""
    async with aiohttp.ClientSession() as session:
        tasks = [fetch(session, url) for url in urls]
        return await asyncio.gather(*tasks)


def io_bound_threads():
    """Alternativa con threads."""
    with ThreadPoolExecutor(max_workers=10) as executor:
        return list(executor.map(fetch_sync, urls))


# CPU-bound: multiprocessing
def cpu_bound(data: list) -> list:
    """Para cálculos pesados - usar multiprocessing."""
    with ProcessPoolExecutor() as executor:
        return list(executor.map(heavy_computation, data))
```

### uvloop para AsyncIO

```python
# uvloop_example.py
"""uvloop: event loop más rápido."""
import asyncio

try:
    import uvloop
    asyncio.set_event_loop_policy(uvloop.EventLoopPolicy())
except ImportError:
    pass  # Fallback a asyncio estándar

# El resto del código igual
# uvloop es 2-4x más rápido que asyncio default
```

---

## Tips Prácticos

| Técnica | Cuándo Usar |
|---------|-------------|
| **Generators** | Procesar datos grandes |
| **__slots__** | Muchas instancias de clase |
| **dict/set** | Búsquedas frecuentes |
| **join()** | Concatenar strings |
| **asyncio** | I/O-bound operations |
| **multiprocessing** | CPU-bound operations |
| **uvloop** | Más velocidad en asyncio |
| **lru_cache** | Funciones puras repetidas |

### lru_cache

```python
# caching.py
"""Caching de funciones."""
from functools import lru_cache


@lru_cache(maxsize=128)
def fibonacci(n: int) -> int:
    """Fibonacci con memoization."""
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)


fibonacci(100)  # Instantáneo por caching
```

---

## Conceptos Relacionados

- [[AsyncIO Deep Dive]] - Concurrencia async
- [[Python GIL]] - Global Interpreter Lock
- [[Memory Management]] - Gestión de memoria
- [[Software Engineering]] - Índice principal

---

*"Premature optimization is the root of all evil, but optimization at the right time is essential."*
