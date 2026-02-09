# Exception Handling Python 🚨

> Manejo robusto de excepciones.

---

## Básico

```python
try:
    result = risky_operation()
except ValueError as e:
    logger.error(f"Invalid value: {e}")
except (TypeError, KeyError) as e:
    logger.error(f"Data error: {e}")
except Exception as e:
    logger.exception("Unexpected error")
    raise
else:
    # Solo si no hubo excepción
    logger.info("Success")
finally:
    # Siempre ejecuta
    cleanup()
```

---

## Custom Exceptions

```python
class AppError(Exception):
    """Base application error."""
    
    def __init__(self, message: str, code: str = "APP_ERROR"):
        self.message = message
        self.code = code
        super().__init__(message)


class NotFoundError(AppError):
    def __init__(self, resource: str, id: str):
        super().__init__(
            message=f"{resource} {id} not found",
            code="NOT_FOUND"
        )


class ValidationError(AppError):
    def __init__(self, field: str, message: str):
        self.field = field
        super().__init__(message=message, code="VALIDATION_ERROR")
```

---

## Re-raising

```python
def process(data):
    try:
        return transform(data)
    except ValueError:
        raise  # Re-raise original
    except Exception as e:
        raise ProcessingError("Failed to process") from e  # Chain
```

---

## Context Manager

```python
from contextlib import suppress


# Ignorar excepciones específicas
with suppress(FileNotFoundError):
    os.remove("temp.txt")
```

---

## Conceptos Relacionados

- [[Error Handling Patterns]] - API errors
- [[Logging Best Practices]] - Logging
- [[Context Managers]] - With statement
- [[Software Engineering]] - Índice

---

*"Catch what you can handle."*
