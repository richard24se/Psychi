# Python Slots Optimization 🎰

> `__slots__` para reducir memoria y acelerar acceso a atributos.

---

## Sin Slots vs Con Slots

```python
# ❌ Sin slots (usa __dict__)
class UserNormal:
    def __init__(self, name, email, age):
        self.name = name
        self.email = email
        self.age = age

# ✅ Con slots (sin __dict__)
class UserOptimized:
    __slots__ = ('name', 'email', 'age')
    
    def __init__(self, name, email, age):
        self.name = name
        self.email = email
        self.age = age
```

---

## Ahorro de Memoria

```python
import sys

normal = UserNormal("Richard", "richard@example.com", 30)
optimized = UserOptimized("Richard", "richard@example.com", 30)

print(sys.getsizeof(normal.__dict__))  # ~104 bytes
# UserOptimized no tiene __dict__

# Con 1M objetos:
# Normal:    ~200MB
# Slots:     ~120MB  (40% menos)
```

| Métrica | Normal | Slots | Ahorro |
|---------|--------|-------|--------|
| Memoria por objeto | ~200B | ~120B | 40% |
| 1M objetos | ~200MB | ~120MB | 80MB |
| Acceso atributo | ~50ns | ~35ns | 30% |

---

## Con Herencia

```python
class Base:
    __slots__ = ('id', 'created_at')

class User(Base):
    __slots__ = ('name', 'email')  # Solo attrs nuevos
    
    def __init__(self, id, name, email):
        self.id = id
        self.name = name
        self.email = email
```

---

## Con Dataclass

```python
from dataclasses import dataclass

@dataclass(slots=True)  # Python 3.10+
class Transaction:
    id: int
    amount: float
    currency: str
    status: str = "pending"
```

---

## Cuándo Usar

| Usar | No usar |
|------|---------|
| Miles/millones de instancias | Pocas instancias |
| Atributos fijos y conocidos | Atributos dinámicos |
| Data classes simples | Clases que necesitan `__dict__` |
| Objetos de cache/buffer | Prototipos rápidos |

---

## Limitaciones

```python
class WithSlots:
    __slots__ = ('x', 'y')

obj = WithSlots()
obj.x = 1

# ❌ Error: no puede agregar atributos dinámicos
obj.z = 3  # AttributeError

# ❌ No funciona con **kwargs naive
# ❌ No tiene __dict__ por defecto
# ❌ No funciona con pickle por defecto (necesita __getstate__/__setstate__)
```

---

## Conceptos Relacionados

- [[Memory Profiling with Memray]] - Profiling memoria
- [[Lazy Evaluation Patterns]] - Reducir memoria
- [[Python GC Tuning]] - Garbage collector

---

*"__slots__ is Python's most underused optimization."*
