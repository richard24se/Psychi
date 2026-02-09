# Decorator Pattern 🎁

> Añadir funcionalidad a objetos dinámicamente.

---

## Problema

```python
# ❌ Subclases para cada combinación
class Coffee:
    def cost(self): return 5

class CoffeeWithMilk(Coffee):
    def cost(self): return 6

class CoffeeWithMilkAndSugar(Coffee):
    def cost(self): return 6.5

# Explosión de clases para cada combinación...
```

---

## Solución

```python
# decorator_pattern.py
"""Decorator pattern para componentes extensibles."""
from abc import ABC, abstractmethod
import logging

logger = logging.getLogger(__name__)


class Beverage(ABC):
    """Componente base."""
    
    @abstractmethod
    def cost(self) -> float:
        pass
    
    @abstractmethod
    def description(self) -> str:
        pass


class Coffee(Beverage):
    """Componente concreto."""
    
    def cost(self) -> float:
        return 5.0
    
    def description(self) -> str:
        return "Coffee"


class Tea(Beverage):
    def cost(self) -> float:
        return 4.0
    
    def description(self) -> str:
        return "Tea"


class BeverageDecorator(Beverage):
    """Decorator base."""
    
    def __init__(self, beverage: Beverage):
        self._beverage = beverage
    
    def cost(self) -> float:
        return self._beverage.cost()
    
    def description(self) -> str:
        return self._beverage.description()


class Milk(BeverageDecorator):
    """Decorator: añade leche."""
    
    def cost(self) -> float:
        return self._beverage.cost() + 1.0
    
    def description(self) -> str:
        return f"{self._beverage.description()} + Milk"


class Sugar(BeverageDecorator):
    """Decorator: añade azúcar."""
    
    def cost(self) -> float:
        return self._beverage.cost() + 0.5
    
    def description(self) -> str:
        return f"{self._beverage.description()} + Sugar"


class Whip(BeverageDecorator):
    """Decorator: añade crema."""
    
    def cost(self) -> float:
        return self._beverage.cost() + 1.5
    
    def description(self) -> str:
        return f"{self._beverage.description()} + Whip"


# Uso: composición dinámica
coffee = Coffee()
coffee = Milk(coffee)
coffee = Sugar(coffee)
coffee = Whip(coffee)

print(coffee.description())  # Coffee + Milk + Sugar + Whip
print(coffee.cost())         # 8.0
```

---

## Python Decorators (Funciones)

```python
# python_decorators.py
"""Python decorators para funciones."""
import functools
import time
import logging

logger = logging.getLogger(__name__)


def log_calls(func):
    """Decorator para logging de llamadas."""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        logger.info(f"Calling {func.__name__}")
        result = func(*args, **kwargs)
        logger.info(f"{func.__name__} returned {result}")
        return result
    return wrapper


def timer(func):
    """Decorator para medir tiempo."""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        logger.info(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper


def retry(max_attempts: int = 3, delay: float = 1.0):
    """Decorator con parámetros para retry."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise
                    logger.warning(f"Retry {attempt + 1}/{max_attempts}")
                    time.sleep(delay)
        return wrapper
    return decorator


# Uso - se pueden apilar
@log_calls
@timer
@retry(max_attempts=3)
def fetch_data(url: str):
    return requests.get(url).json()
```

---

## Async Decorator

```python
# async_decorator.py
"""Decorators para funciones async."""
import asyncio


def async_retry(max_attempts: int = 3):
    def decorator(func):
        @functools.wraps(func)
        async def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return await func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise
                    await asyncio.sleep(1)
        return wrapper
    return decorator


@async_retry(max_attempts=3)
async def fetch_api(url: str):
    async with httpx.AsyncClient() as client:
        return await client.get(url)
```

---

## Conceptos Relacionados

- [[Strategy Pattern]] - Comportamiento intercambiable
- [[Factory Pattern]] - Crear decorators
- [[Python Advanced]] - Decorators en Python
- [[Software Engineering]] - Índice principal

---

*"Attach responsibilities dynamically without subclassing."*
