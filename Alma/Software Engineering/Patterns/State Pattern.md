# State Pattern 🔄

> Cambiar comportamiento basado en estado.

---

## Problema

```python
# ❌ Múltiples if/else para estado
class Order:
    def process(self):
        if self.status == "pending":
            self.status = "processing"
        elif self.status == "processing":
            self.status = "shipped"
        elif self.status == "shipped":
            raise Error("Cannot process shipped order")
```

---

## Solución

```python
from abc import ABC, abstractmethod


class OrderState(ABC):
    @abstractmethod
    def process(self, order: "Order") -> None: ...
    
    @abstractmethod
    def cancel(self, order: "Order") -> None: ...


class PendingState(OrderState):
    def process(self, order):
        print("Processing order...")
        order.state = ProcessingState()
    
    def cancel(self, order):
        print("Order cancelled")
        order.state = CancelledState()


class ProcessingState(OrderState):
    def process(self, order):
        print("Shipping order...")
        order.state = ShippedState()
    
    def cancel(self, order):
        raise ValueError("Cannot cancel processing order")


class ShippedState(OrderState):
    def process(self, order):
        raise ValueError("Already shipped")
    
    def cancel(self, order):
        raise ValueError("Cannot cancel shipped order")


class Order:
    def __init__(self):
        self.state: OrderState = PendingState()
    
    def process(self):
        self.state.process(self)
    
    def cancel(self):
        self.state.cancel(self)


# Uso
order = Order()
order.process()  # → ProcessingState
order.process()  # → ShippedState
```

---

## Conceptos Relacionados

- [[Strategy Pattern]] - Similar
- [[Command Pattern]] - Acciones
- [[State Machine]] - FSM
- [[Software Engineering]] - Índice

---

*"Let state dictate behavior."*
