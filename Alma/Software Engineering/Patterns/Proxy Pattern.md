# Proxy Pattern 🔲

> Controlar acceso a objetos.

---

## Tipos

```
┌─────────────────────────────────────────────────────────────────┐
│                      Proxy Types                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Protection    │  Virtual      │  Cache/Smart                  │
│  ──────────    │  ───────      │  ───────────                  │
│  Access ctrl   │  Lazy load    │  Add behavior                 │
│  Auth check    │  Heavy object │  Logging, cache               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Protection Proxy

```python
from abc import ABC, abstractmethod


class Database(ABC):
    @abstractmethod
    def query(self, sql: str) -> list: ...


class RealDatabase(Database):
    def query(self, sql: str) -> list:
        return execute_sql(sql)


class ProtectionProxy(Database):
    def __init__(self, db: Database, user_role: str):
        self._db = db
        self._role = user_role
    
    def query(self, sql: str) -> list:
        if "DELETE" in sql.upper() and self._role != "admin":
            raise PermissionError("Only admins can delete")
        
        return self._db.query(sql)
```

---

## Virtual Proxy (Lazy Loading)

```python
class HeavyObject:
    def __init__(self):
        self._load_data()  # Expensive
    
    def process(self): ...


class LazyProxy:
    def __init__(self):
        self._object = None
    
    def _ensure_loaded(self):
        if self._object is None:
            self._object = HeavyObject()
    
    def process(self):
        self._ensure_loaded()
        return self._object.process()
```

---

## Logging Proxy

```python
class LoggingProxy(Database):
    def __init__(self, db: Database):
        self._db = db
    
    def query(self, sql: str) -> list:
        logger.info(f"Query: {sql}")
        start = time.time()
        
        result = self._db.query(sql)
        
        logger.info(f"Duration: {time.time() - start:.3f}s")
        return result
```

---

## Conceptos Relacionados

- [[Decorator Pattern]] - Similar
- [[Adapter Pattern]] - Interface
- [[Facade Pattern]] - Simplify
- [[Software Engineering]] - Índice

---

*"Control access transparently."*
