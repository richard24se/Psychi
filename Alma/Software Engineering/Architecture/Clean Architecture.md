# Clean Architecture 🏛️

> "La arquitectura es sobre la estructura del código, no sobre los frameworks." - Robert C. Martin

---

## Contenido

1. [Concepto](#concepto)
2. [Las Capas](#las-capas)
3. [La Regla de Dependencia](#la-regla-de-dependencia)
4. [Implementación](#implementación)

---

## Concepto

**Clean Architecture** organiza el código en capas concéntricas donde las dependencias apuntan hacia adentro.

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                      │
│    ┌──────────────────────────────────────────────────────────┐     │
│    │                    FRAMEWORKS & DRIVERS                   │     │
│    │          Web, DB, UI, External Interfaces                 │     │
│    │    ┌──────────────────────────────────────────────┐      │     │
│    │    │           INTERFACE ADAPTERS                  │      │     │
│    │    │     Controllers, Gateways, Presenters         │      │     │
│    │    │    ┌──────────────────────────────────┐      │      │     │
│    │    │    │       APPLICATION LAYER          │      │      │     │
│    │    │    │         Use Cases                │      │      │     │
│    │    │    │    ┌──────────────────────┐     │      │      │     │
│    │    │    │    │      DOMAIN          │     │      │      │     │
│    │    │    │    │    Entities          │     │      │      │     │
│    │    │    │    │   Business Rules     │     │      │      │     │
│    │    │    │    └──────────────────────┘     │      │      │     │
│    │    │    └──────────────────────────────────┘      │      │     │
│    │    └──────────────────────────────────────────────┘      │     │
│    └──────────────────────────────────────────────────────────┘     │
│                                                                      │
│                    Dependencias → hacia adentro                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Las Capas

| Capa | Contenido | Cambia por |
|------|-----------|------------|
| **Domain** | Entities, Business Rules | Cambios en el negocio |
| **Application** | Use Cases, Interfaces | Nuevas funcionalidades |
| **Interface Adapters** | Controllers, Repos | Cambios en API, BD |
| **Frameworks** | Web, DB drivers | Cambio de tecnología |

---

## La Regla de Dependencia

> Las dependencias del código fuente solo pueden apuntar **hacia adentro**.

- Domain no conoce nada externo
- Application conoce Domain
- Interface Adapters conoce Application
- Frameworks conoce todo

---

## Implementación

### Estructura de Proyecto

```
src/
├── domain/                         # 💎 Centro - Reglas de negocio
│   ├── entities/
│   │   ├── __init__.py
│   │   └── order.py
│   └── value_objects/
│       ├── __init__.py
│       └── money.py
│
├── application/                    # 🎯 Casos de uso
│   ├── interfaces/                 # Puertos (abstracciones)
│   │   ├── __init__.py
│   │   ├── order_repository.py
│   │   └── payment_gateway.py
│   └── use_cases/
│       ├── __init__.py
│       ├── create_order.py
│       └── process_payment.py
│
├── infrastructure/                 # 🔧 Implementaciones
│   ├── persistence/
│   │   ├── __init__.py
│   │   ├── sqlalchemy_order_repo.py
│   │   └── models.py
│   └── external/
│       ├── __init__.py
│       └── stripe_gateway.py
│
└── interfaces/                     # 🌐 Puntos de entrada
    ├── api/
    │   ├── __init__.py
    │   ├── routes.py
    │   └── schemas.py
    └── cli/
        └── commands.py
```

### Domain Layer

```python
# domain/entities/order.py
"""Entidad Order - Reglas de negocio puras."""
from dataclasses import dataclass, field
from datetime import datetime
from typing import List
from uuid import UUID, uuid4
from domain.value_objects.money import Money
import logging

logger = logging.getLogger(__name__)


@dataclass
class OrderItem:
    """Item de una orden."""
    product_id: str
    quantity: int
    unit_price: Money
    
    def total(self) -> Money:
        """Calcula total del item."""
        return self.unit_price * self.quantity


@dataclass
class Order:
    """
    Entidad Order - Aggregate Root.
    
    Contiene reglas de negocio de órdenes.
    NO conoce base de datos, APIs, ni frameworks.
    """
    id: UUID = field(default_factory=uuid4)
    customer_id: str = ""
    items: List[OrderItem] = field(default_factory=list)
    status: str = "pending"
    created_at: datetime = field(default_factory=datetime.utcnow)
    
    # Regla de negocio: mínimo de compra
    MINIMUM_ORDER_AMOUNT = Money(10.00)
    
    def add_item(self, product_id: str, quantity: int, price: Money) -> None:
        """
        Agrega item a la orden.
        
        Args:
            product_id: ID del producto.
            quantity: Cantidad.
            price: Precio unitario.
        
        Raises:
            ValueError: Si cantidad es inválida.
        """
        if quantity <= 0:
            raise ValueError("Quantity must be positive")
        
        self.items.append(OrderItem(product_id, quantity, price))
        logger.debug(f"Added item {product_id} to order {self.id}")
    
    def calculate_total(self) -> Money:
        """Calcula el total de la orden."""
        total = Money(0)
        for item in self.items:
            total = total + item.total()
        return total
    
    def can_checkout(self) -> bool:
        """
        Verifica si la orden puede procesarse.
        
        Regla de negocio: orden debe superar mínimo.
        """
        return (
            len(self.items) > 0 and
            self.calculate_total() >= self.MINIMUM_ORDER_AMOUNT
        )
    
    def confirm(self) -> None:
        """Confirma la orden."""
        if not self.can_checkout():
            raise ValueError("Order does not meet minimum requirements")
        self.status = "confirmed"
        logger.info(f"Order {self.id} confirmed")
```

### Application Layer

```python
# application/interfaces/order_repository.py
"""Puerto para repositorio de órdenes."""
from typing import Protocol, Optional
from uuid import UUID
from domain.entities.order import Order


class OrderRepository(Protocol):
    """
    Puerto para persistencia de órdenes.
    
    Define el contrato, NO la implementación.
    """
    
    def save(self, order: Order) -> None:
        """Guarda orden."""
        ...
    
    def find_by_id(self, order_id: UUID) -> Optional[Order]:
        """Busca orden por ID."""
        ...
```

```python
# application/use_cases/create_order.py
"""Caso de uso: Crear orden."""
from dataclasses import dataclass
from typing import List
import logging
from domain.entities.order import Order
from domain.value_objects.money import Money
from application.interfaces.order_repository import OrderRepository

logger = logging.getLogger(__name__)


@dataclass
class CreateOrderRequest:
    """DTO de entrada."""
    customer_id: str
    items: List[dict]  # [{product_id, quantity, price}]


@dataclass
class CreateOrderResponse:
    """DTO de salida."""
    order_id: str
    total: float
    status: str


class CreateOrderUseCase:
    """
    Caso de uso: Crear una orden.
    
    Orquesta la lógica de negocio sin conocer
    detalles de infraestructura.
    """
    
    def __init__(self, order_repository: OrderRepository):
        self.order_repository = order_repository
    
    def execute(self, request: CreateOrderRequest) -> CreateOrderResponse:
        """
        Ejecuta el caso de uso.
        
        Args:
            request: Datos de la orden.
        
        Returns:
            CreateOrderResponse: Resultado.
        """
        logger.info(f"Creating order for customer {request.customer_id}")
        
        # Crear orden usando Domain
        order = Order(customer_id=request.customer_id)
        
        for item in request.items:
            order.add_item(
                product_id=item["product_id"],
                quantity=item["quantity"],
                price=Money(item["price"])
            )
        
        # Validar reglas de negocio
        if not order.can_checkout():
            raise ValueError("Order does not meet minimum requirements")
        
        # Persistir (sin saber cómo)
        self.order_repository.save(order)
        
        logger.info(f"Order {order.id} created successfully")
        
        return CreateOrderResponse(
            order_id=str(order.id),
            total=order.calculate_total().amount,
            status=order.status
        )
```

### Infrastructure Layer

```python
# infrastructure/persistence/sqlalchemy_order_repo.py
"""Implementación SQLAlchemy del repositorio."""
from typing import Optional
from uuid import UUID
import logging
from sqlalchemy.orm import Session
from domain.entities.order import Order, OrderItem
from domain.value_objects.money import Money
from application.interfaces.order_repository import OrderRepository
from infrastructure.persistence.models import OrderModel, OrderItemModel

logger = logging.getLogger(__name__)


class SQLAlchemyOrderRepository(OrderRepository):
    """
    Repositorio de órdenes con SQLAlchemy.
    
    Implementa el puerto definido en Application layer.
    """
    
    def __init__(self, session: Session):
        self.session = session
    
    def save(self, order: Order) -> None:
        """Guarda orden en base de datos."""
        logger.info(f"Saving order {order.id} to database")
        
        order_model = OrderModel(
            id=str(order.id),
            customer_id=order.customer_id,
            status=order.status,
            created_at=order.created_at
        )
        
        for item in order.items:
            item_model = OrderItemModel(
                product_id=item.product_id,
                quantity=item.quantity,
                unit_price=item.unit_price.amount
            )
            order_model.items.append(item_model)
        
        self.session.add(order_model)
        self.session.commit()
        
        logger.info(f"Order {order.id} saved successfully")
    
    def find_by_id(self, order_id: UUID) -> Optional[Order]:
        """Busca orden por ID."""
        model = self.session.query(OrderModel).filter_by(
            id=str(order_id)
        ).first()
        
        if not model:
            return None
        
        # Mapear de modelo a entidad
        order = Order(
            id=UUID(model.id),
            customer_id=model.customer_id,
            status=model.status,
            created_at=model.created_at
        )
        
        for item_model in model.items:
            order.items.append(OrderItem(
                product_id=item_model.product_id,
                quantity=item_model.quantity,
                unit_price=Money(item_model.unit_price)
            ))
        
        return order
```

### Interface Layer

```python
# interfaces/api/routes.py
"""API REST endpoints."""
from fastapi import APIRouter, Depends, HTTPException
import logging
from interfaces.api.schemas import CreateOrderSchema
from application.use_cases.create_order import (
    CreateOrderUseCase,
    CreateOrderRequest
)
from infrastructure.persistence.sqlalchemy_order_repo import (
    SQLAlchemyOrderRepository
)
from infrastructure.database import get_session

logger = logging.getLogger(__name__)
router = APIRouter()


@router.post("/orders")
def create_order(
    data: CreateOrderSchema,
    session = Depends(get_session)
):
    """
    Endpoint para crear orden.
    
    Conecta HTTP con el caso de uso.
    """
    # Crear dependencias
    repository = SQLAlchemyOrderRepository(session)
    use_case = CreateOrderUseCase(repository)
    
    # Ejecutar caso de uso
    try:
        request = CreateOrderRequest(
            customer_id=data.customer_id,
            items=data.items
        )
        response = use_case.execute(request)
        
        return {
            "order_id": response.order_id,
            "total": response.total,
            "status": response.status
        }
    
    except ValueError as e:
        logger.warning(f"Order creation failed: {e}")
        raise HTTPException(status_code=400, detail=str(e))
```

---

## Beneficios

1. **Independencia de frameworks**: El negocio no depende de FastAPI, Django, etc.
2. **Testable**: Domain y Application se testean sin BD ni HTTP
3. **Independencia de UI**: Mismo negocio para web, CLI, mobile
4. **Independencia de BD**: Cambiar de MySQL a MongoDB sin tocar negocio

---

## Conceptos Relacionados

- [[Hexagonal Architecture]] - Arquitectura similar (Ports & Adapters)
- [[05-Dependency Inversion Principle]] - Base de Clean Architecture
- [[DDD - Domain Driven Design]] - Modelado del dominio
- [[Repository Pattern]] - Abstracción de datos
- [[Software Engineering]] - Índice principal

---

*"The center of your application is not the database. Nor is it the framework. The center is the use cases."*
