# Domain Driven Design 🎯

> Diseño de software centrado en el dominio del negocio.

---

## Conceptos Core

```
┌─────────────────────────────────────────────────────────────────┐
│                      DDD Building Blocks                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Entities            │  Value Objects    │  Aggregates          │
│  - Identidad única   │  - Sin identidad  │  - Grupo de entities │
│  - Ciclo de vida     │  - Inmutables     │  - Root entity       │
│                      │  - Igualdad valor │  - Transaccional     │
├──────────────────────┴───────────────────┴──────────────────────┤
│  Domain Services     │  Repositories     │  Domain Events       │
│  - Lógica sin estado │  - Persistencia   │  - Algo que pasó     │
│  - Entre aggregates  │  - Abstracción BD │  - Inmutables        │
└─────────────────────────────────────────────────────────────────┘
```

---

## Entity

```python
# entities.py
"""Entities con identidad."""
from dataclasses import dataclass, field
from datetime import datetime
from typing import List
import uuid


@dataclass
class Entity:
    """Base entity con identidad."""
    id: str = field(default_factory=lambda: str(uuid.uuid4()))
    
    def __eq__(self, other):
        if not isinstance(other, Entity):
            return False
        return self.id == other.id
    
    def __hash__(self):
        return hash(self.id)


@dataclass
class User(Entity):
    """Entity de usuario."""
    email: str = ""
    name: str = ""
    created_at: datetime = field(default_factory=datetime.utcnow)
    
    def change_email(self, new_email: str):
        """Cambio de email con validación."""
        if not "@" in new_email:
            raise ValueError("Invalid email")
        self.email = new_email
```

---

## Value Object

```python
# value_objects.py
"""Value objects inmutables."""
from dataclasses import dataclass


@dataclass(frozen=True)
class Money:
    """Value object para dinero."""
    amount: float
    currency: str
    
    def __post_init__(self):
        if self.amount < 0:
            raise ValueError("Amount cannot be negative")
    
    def add(self, other: "Money") -> "Money":
        if self.currency != other.currency:
            raise ValueError("Cannot add different currencies")
        return Money(self.amount + other.amount, self.currency)
    
    def multiply(self, factor: float) -> "Money":
        return Money(self.amount * factor, self.currency)


@dataclass(frozen=True)
class Address:
    """Value object para dirección."""
    street: str
    city: str
    country: str
    postal_code: str


# Igualdad por valor
addr1 = Address("Main St", "Lima", "PE", "15001")
addr2 = Address("Main St", "Lima", "PE", "15001")
assert addr1 == addr2  # True, mismo valor
```

---

## Aggregate

```python
# aggregates.py
"""Aggregates con root entity."""
from dataclasses import dataclass, field
from typing import List
from enum import Enum


class OrderStatus(Enum):
    PENDING = "pending"
    CONFIRMED = "confirmed"
    SHIPPED = "shipped"
    DELIVERED = "delivered"


@dataclass
class OrderItem:
    """Value object de item."""
    product_id: str
    quantity: int
    unit_price: Money


@dataclass
class Order(Entity):
    """Aggregate root de Order."""
    user_id: str = ""
    items: List[OrderItem] = field(default_factory=list)
    status: OrderStatus = OrderStatus.PENDING
    
    def add_item(self, product_id: str, quantity: int, price: Money):
        """Agrega item al pedido."""
        if self.status != OrderStatus.PENDING:
            raise ValueError("Cannot modify confirmed order")
        
        self.items.append(OrderItem(product_id, quantity, price))
    
    def confirm(self):
        """Confirma el pedido."""
        if not self.items:
            raise ValueError("Cannot confirm empty order")
        self.status = OrderStatus.CONFIRMED
    
    @property
    def total(self) -> Money:
        """Calcula total del pedido."""
        if not self.items:
            return Money(0, "USD")
        
        total = Money(0, self.items[0].unit_price.currency)
        for item in self.items:
            total = total.add(item.unit_price.multiply(item.quantity))
        return total
```

---

## Domain Service

```python
# domain_services.py
"""Domain services para lógica cross-aggregate."""

class PricingService:
    """Servicio de pricing."""
    
    def calculate_discount(self, user: User, order: Order) -> Money:
        """Calcula descuento basado en usuario y pedido."""
        discount = Money(0, order.total.currency)
        
        # Lógica de descuento que involucra múltiples aggregates
        if user.is_premium:
            discount = order.total.multiply(0.1)
        
        return discount
```

---

## Conceptos Relacionados

- [[Clean Architecture]] - Capas de dominio
- [[Repository Pattern]] - Persistencia
- [[Event-Driven Architecture]] - Domain events
- [[Software Engineering]] - Índice principal

---

*"Focus on the core domain and domain logic."*
