# Observer Pattern 👀

> Notificar cambios de estado a múltiples suscriptores.

---

## Problema

```python
# ❌ Código acoplado para notificaciones
class Order:
    def complete(self):
        self.status = "completed"
        
        # Notificar a todos manualmente
        email_service.send("Order completed")
        sms_service.send("Order completed")
        analytics.track("order_completed")
        inventory.update()
        # ... más notificaciones
```

---

## Solución

```python
# observer.py
"""Observer pattern para notificaciones."""
from abc import ABC, abstractmethod
from typing import List
import logging

logger = logging.getLogger(__name__)


class Observer(ABC):
    """Interfaz de observador."""
    
    @abstractmethod
    def update(self, event: str, data: dict) -> None:
        """Recibe notificación del subject."""
        pass


class Subject:
    """Subject observable."""
    
    def __init__(self):
        self._observers: List[Observer] = []
    
    def attach(self, observer: Observer) -> None:
        if observer not in self._observers:
            self._observers.append(observer)
            logger.info(f"Attached {observer.__class__.__name__}")
    
    def detach(self, observer: Observer) -> None:
        self._observers.remove(observer)
    
    def notify(self, event: str, data: dict = None) -> None:
        for observer in self._observers:
            observer.update(event, data or {})


# Observers concretos
class EmailNotifier(Observer):
    def update(self, event: str, data: dict) -> None:
        logger.info(f"[Email] Event: {event}, Data: {data}")


class SMSNotifier(Observer):
    def update(self, event: str, data: dict) -> None:
        logger.info(f"[SMS] Event: {event}, Data: {data}")


class AnalyticsTracker(Observer):
    def update(self, event: str, data: dict) -> None:
        logger.info(f"[Analytics] Tracking: {event}")


# Subject que usa observers
class Order(Subject):
    def __init__(self, order_id: str):
        super().__init__()
        self.order_id = order_id
        self.status = "pending"
    
    def complete(self):
        self.status = "completed"
        self.notify("order.completed", {"order_id": self.order_id})
    
    def cancel(self):
        self.status = "cancelled"
        self.notify("order.cancelled", {"order_id": self.order_id})


# Uso
order = Order("123")
order.attach(EmailNotifier())
order.attach(SMSNotifier())
order.attach(AnalyticsTracker())

order.complete()  # Notifica a todos
```

---

## Con Callbacks (Más Pythonic)

```python
# callback_observer.py
"""Observer con callbacks y decoradores."""
from typing import Callable, Dict, List


class EventEmitter:
    """Event emitter estilo Node.js."""
    
    def __init__(self):
        self._handlers: Dict[str, List[Callable]] = {}
    
    def on(self, event: str, handler: Callable) -> None:
        """Registra handler para evento."""
        if event not in self._handlers:
            self._handlers[event] = []
        self._handlers[event].append(handler)
    
    def off(self, event: str, handler: Callable) -> None:
        """Remueve handler."""
        if event in self._handlers:
            self._handlers[event].remove(handler)
    
    def emit(self, event: str, *args, **kwargs) -> None:
        """Emite evento a todos los handlers."""
        for handler in self._handlers.get(event, []):
            handler(*args, **kwargs)


# Uso
emitter = EventEmitter()

@emitter.on("order.completed")
def send_email(order_id):
    print(f"Email sent for order {order_id}")

emitter.emit("order.completed", order_id="123")
```

---

## Async Observer

```python
# async_observer.py
"""Observer async para alta concurrencia."""
import asyncio


class AsyncEventEmitter:
    def __init__(self):
        self._handlers = {}
    
    def on(self, event: str):
        def decorator(func):
            if event not in self._handlers:
                self._handlers[event] = []
            self._handlers[event].append(func)
            return func
        return decorator
    
    async def emit(self, event: str, *args, **kwargs):
        handlers = self._handlers.get(event, [])
        await asyncio.gather(*[h(*args, **kwargs) for h in handlers])


# Uso
emitter = AsyncEventEmitter()

@emitter.on("user.created")
async def send_welcome_email(user):
    await email_service.send(user.email, "Welcome!")

@emitter.on("user.created")
async def create_default_settings(user):
    await settings_service.create_defaults(user.id)

await emitter.emit("user.created", user=new_user)
```

---

## Conceptos Relacionados

- [[Event-Driven Architecture]] - Arquitectura de eventos
- [[Strategy Pattern]] - Comportamiento intercambiable
- [[Clean Architecture]] - Desacoplamiento
- [[Software Engineering]] - Índice principal

---

*"Don't call us, we'll call you."*
