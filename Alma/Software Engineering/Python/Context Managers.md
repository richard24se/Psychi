# Context Managers 🚪

> Gestión automática de recursos con `with`.

---

## Protocol

```python
class FileManager:
    """Context manager para archivos."""
    
    def __init__(self, path: str, mode: str = "r"):
        self.path = path
        self.mode = mode
        self.file = None
    
    def __enter__(self):
        self.file = open(self.path, self.mode)
        return self.file
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.file:
            self.file.close()
        return False  # No suprimir excepciones


with FileManager("data.txt", "w") as f:
    f.write("Hello")
```

---

## contextlib

```python
from contextlib import contextmanager, asynccontextmanager
import logging

logger = logging.getLogger(__name__)


@contextmanager
def timer(name: str):
    """Mide tiempo de ejecución."""
    import time
    start = time.perf_counter()
    try:
        yield
    finally:
        elapsed = time.perf_counter() - start
        logger.info(f"{name} took {elapsed:.4f}s")


with timer("processing"):
    process_data()


@asynccontextmanager
async def db_transaction(session):
    """Transacción async."""
    try:
        yield session
        await session.commit()
    except Exception:
        await session.rollback()
        raise
```

---

## Conceptos Relacionados

- [[AsyncIO Deep Dive]] - Async context managers
- [[SQLAlchemy Async]] - DB transactions
- [[Software Engineering]] - Índice

---

*"Enter, execute, exit - always clean up."*
