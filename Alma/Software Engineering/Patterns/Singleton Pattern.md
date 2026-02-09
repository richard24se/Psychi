# Singleton Pattern 🔂

> Una única instancia compartida.

---

## Problema

```python
# ❌ Múltiples instancias de configuración
config1 = Config()  # Lee archivo
config2 = Config()  # Lee archivo otra vez
# Desperdicio de recursos
```

---

## Implementación Básica

```python
class Singleton:
    _instance = None
    
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance


# Uso
s1 = Singleton()
s2 = Singleton()
assert s1 is s2  # True
```

---

## Con Metaclass

```python
class SingletonMeta(type):
    _instances = {}
    
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]


class Database(metaclass=SingletonMeta):
    def __init__(self, url: str):
        self.url = url
        self.connect()
```

---

## Module Singleton (Pythonic)

```python
# config.py
class _Config:
    def __init__(self):
        self.settings = load_settings()

config = _Config()  # Singleton a nivel de módulo


# uso.py
from config import config  # Siempre la misma instancia
```

---

## Cuándo Usar

| ✅ Usar | ❌ Evitar |
|--------|----------|
| Database pool | Estado mutable global |
| Configuration | Testing difícil |
| Logging | Acoplamiento alto |

---

## Conceptos Relacionados

- [[Factory Pattern]] - Creación
- [[Dependency Injection FastAPI]] - Alternativa
- [[Metaclasses]] - Meta
- [[Software Engineering]] - Índice

---

*"One instance to rule them all."*
