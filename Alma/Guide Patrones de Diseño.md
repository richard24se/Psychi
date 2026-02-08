# Guía de Patrones de Diseño 🏗️

Patrones arquitectónicos y de diseño para software robusto y escalable.

---

## Contenido

1. [MVC - Model View Controller](#mvc---model-view-controller)
2. [DDD - Domain-Driven Design](#ddd---domain-driven-design)
3. [Event-Driven Architecture](#event-driven-architecture)
4. [Circuit Breaker](#circuit-breaker)
5. [Cache Aside](#cache-aside)
6. [Patrones Modernos](#patrones-modernos)

---

# MVC - Model View Controller

## Concepto

**MVC** separa la aplicación en tres componentes:

```
┌─────────────────────────────────────────────────────────┐
│                        Usuario                          │
└────────────────────────────┬────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────┐
│                      Controller                          │
│              (Recibe y procesa requests)                 │
└─────────────────────────────┬────────────────────────────┘
                              │
            ┌─────────────────┴─────────────────┐
            │                                   │
            ▼                                   ▼
┌───────────────────────┐          ┌───────────────────────┐
│        Model          │          │         View          │
│   (Datos y lógica     │◄────────►│    (Presentación)     │
│    de negocio)        │          │                       │
└───────────────────────┘          └───────────────────────┘
```

## Responsabilidades

| Componente | Responsabilidad |
|------------|-----------------|
| **Model** | Datos, lógica de negocio, validación |
| **View** | Presentación, UI, templates |
| **Controller** | Routing, coordina Model y View |

## Ejemplo en Python (Flask)

### Model

```python
# models/user.py
"""Modelo de Usuario."""
from dataclasses import dataclass
from typing import Optional
import logging

logger = logging.getLogger(__name__)


@dataclass
class User:
    """
    Entidad de usuario.
    
    Attributes:
        id: Identificador único.
        email: Email del usuario.
        name: Nombre del usuario.
        is_active: Si el usuario está activo.
    """
    id: Optional[int] = None
    email: str = ""
    name: str = ""
    is_active: bool = True
    
    def validate(self) -> list[str]:
        """
        Valida los datos del usuario.
        
        Returns:
            list: Lista de errores de validación.
        """
        errors = []
        if not self.email or "@" not in self.email:
            errors.append("Email inválido")
        if not self.name or len(self.name) < 2:
            errors.append("Nombre muy corto")
        return errors


class UserRepository:
    """Repositorio para persistencia de usuarios."""
    
    def __init__(self, db):
        self.db = db
    
    def find_by_id(self, user_id: int) -> Optional[User]:
        """Busca usuario por ID."""
        logger.info(f"Buscando usuario: {user_id}")
        data = self.db.query("SELECT * FROM users WHERE id = ?", user_id)
        return User(**data) if data else None
    
    def save(self, user: User) -> User:
        """Guarda o actualiza usuario."""
        logger.info(f"Guardando usuario: {user.email}")
        # ... implementación
        return user
```

### View

```python
# views/user_views.py
"""Templates y rendering de usuarios."""
from flask import render_template


def render_user_profile(user, orders):
    """
    Renderiza perfil de usuario.
    
    Args:
        user: Instancia de User.
        orders: Lista de pedidos del usuario.
    
    Returns:
        str: HTML renderizado.
    """
    return render_template(
        "user/profile.html",
        user=user,
        orders=orders,
        total_orders=len(orders)
    )


def render_user_list(users):
    """Renderiza lista de usuarios."""
    return render_template("user/list.html", users=users)
```

### Controller

```python
# controllers/user_controller.py
"""Controller de usuarios."""
from flask import Blueprint, request, redirect, flash
from models.user import User, UserRepository
from views.user_views import render_user_profile, render_user_list
import logging

logger = logging.getLogger(__name__)
user_bp = Blueprint("users", __name__)


@user_bp.route("/users/<int:user_id>")
def show_user(user_id: int):
    """
    Muestra perfil de usuario.
    
    Args:
        user_id: ID del usuario.
    
    Returns:
        str: Vista renderizada.
    """
    repo = UserRepository(db)
    user = repo.find_by_id(user_id)
    
    if not user:
        logger.warning(f"Usuario no encontrado: {user_id}")
        flash("Usuario no encontrado")
        return redirect("/")
    
    orders = order_service.get_by_user(user_id)
    return render_user_profile(user, orders)


@user_bp.route("/users", methods=["POST"])
def create_user():
    """Crea nuevo usuario."""
    user = User(
        email=request.form["email"],
        name=request.form["name"]
    )
    
    errors = user.validate()
    if errors:
        flash(", ".join(errors))
        return redirect("/users/new")
    
    repo = UserRepository(db)
    repo.save(user)
    
    logger.info(f"Usuario creado: {user.email}")
    return redirect(f"/users/{user.id}")
```

---

# DDD - Domain-Driven Design

## Conceptos Clave

| Concepto | Descripción |
|----------|-------------|
| **Bounded Context** | Límite donde un modelo tiene significado |
| **Entity** | Objeto con identidad única |
| **Value Object** | Objeto sin identidad, inmutable |
| **Aggregate** | Grupo de objetos tratados como unidad |
| **Repository** | Abstracción de persistencia |
| **Domain Service** | Lógica que no pertenece a una entidad |

## Estructura de Proyecto DDD

```
src/
├── domain/                    # 💎 Core del negocio
│   ├── orders/
│   │   ├── entities.py        # Order, OrderItem
│   │   ├── value_objects.py   # Money, Address
│   │   ├── repositories.py    # OrderRepository (interface)
│   │   └── services.py        # OrderService
│   └── customers/
│       ├── entities.py
│       └── repositories.py
├── application/               # 🎯 Casos de uso
│   ├── commands/
│   │   └── create_order.py
│   └── queries/
│       └── get_order.py
├── infrastructure/            # 🔧 Implementaciones
│   ├── persistence/
│   │   ├── sqlalchemy_repos.py
│   │   └── models.py
│   └── external/
│       └── payment_gateway.py
└── interfaces/                # 🌐 APIs, CLI, etc.
    ├── api/
    │   └── routes.py
    └── cli/
        └── commands.py
```

## Ejemplo: Entities y Value Objects

```python
# domain/orders/value_objects.py
"""Value Objects del dominio de órdenes."""
from dataclasses import dataclass
from decimal import Decimal


@dataclass(frozen=True)  # Inmutable
class Money:
    """
    Representa un valor monetario.
    
    Value Object: sin identidad, comparado por valor.
    """
    amount: Decimal
    currency: str = "USD"
    
    def __add__(self, other: "Money") -> "Money":
        if self.currency != other.currency:
            raise ValueError("Cannot add different currencies")
        return Money(self.amount + other.amount, self.currency)
    
    def __mul__(self, quantity: int) -> "Money":
        return Money(self.amount * quantity, self.currency)


@dataclass(frozen=True)
class Address:
    """Dirección de envío."""
    street: str
    city: str
    country: str
    postal_code: str
```

```python
# domain/orders/entities.py
"""Entities del dominio de órdenes."""
from dataclasses import dataclass, field
from datetime import datetime
from typing import List
from uuid import UUID, uuid4
from .value_objects import Money, Address


@dataclass
class OrderItem:
    """Item de una orden."""
    product_id: str
    quantity: int
    unit_price: Money
    
    @property
    def total(self) -> Money:
        return self.unit_price * self.quantity


@dataclass
class Order:
    """
    Aggregate Root para órdenes.
    
    Entity: tiene identidad única (id).
    """
    id: UUID = field(default_factory=uuid4)
    customer_id: str = ""
    items: List[OrderItem] = field(default_factory=list)
    shipping_address: Address = None
    status: str = "pending"
    created_at: datetime = field(default_factory=datetime.utcnow)
    
    def add_item(self, product_id: str, quantity: int, price: Money):
        """Agrega item a la orden."""
        self.items.append(OrderItem(product_id, quantity, price))
    
    def calculate_total(self) -> Money:
        """Calcula total de la orden."""
        total = Money(Decimal("0"))
        for item in self.items:
            total = total + item.total
        return total
    
    def confirm(self):
        """Confirma la orden."""
        if not self.items:
            raise ValueError("Cannot confirm empty order")
        self.status = "confirmed"
```

---

# Event-Driven Architecture

## Concepto

Los componentes se comunican via **eventos** en lugar de llamadas directas:

```
┌─────────────────┐     publishes     ┌─────────────────┐
│    Service A    │ ───────────────►  │   Event Bus     │
│  (Order Service)│                   │                 │
└─────────────────┘                   └────────┬────────┘
                                               │ delivers
                         ┌─────────────────────┼────────────────────┐
                         ▼                     ▼                    ▼
               ┌─────────────────┐   ┌─────────────────┐  ┌─────────────────┐
               │   Service B     │   │   Service C     │  │   Service D     │
               │ (Inventory)     │   │ (Notification)  │  │  (Analytics)    │
               └─────────────────┘   └─────────────────┘  └─────────────────┘
```

## Implementación

```python
# events/core.py
"""Sistema de eventos."""
from dataclasses import dataclass, field
from datetime import datetime
from typing import Callable, Dict, List
import logging

logger = logging.getLogger(__name__)


@dataclass
class Event:
    """Evento base del sistema."""
    type: str
    data: dict
    timestamp: datetime = field(default_factory=datetime.utcnow)
    event_id: str = field(default_factory=lambda: str(uuid4()))


class EventBus:
    """Bus de eventos para publicar/suscribir."""
    
    def __init__(self):
        self._handlers: Dict[str, List[Callable]] = {}
    
    def subscribe(self, event_type: str, handler: Callable):
        """
        Suscribe un handler a un tipo de evento.
        
        Args:
            event_type: Tipo de evento.
            handler: Función que maneja el evento.
        """
        if event_type not in self._handlers:
            self._handlers[event_type] = []
        self._handlers[event_type].append(handler)
        logger.info(f"Handler subscribed to: {event_type}")
    
    def publish(self, event: Event):
        """
        Publica un evento a todos los suscriptores.
        
        Args:
            event: Evento a publicar.
        """
        logger.info(f"Publishing event: {event.type}")
        handlers = self._handlers.get(event.type, [])
        
        for handler in handlers:
            try:
                handler(event)
            except Exception as e:
                logger.error(f"Handler error for {event.type}: {e}")


# Instancia global
event_bus = EventBus()
```

```python
# events/handlers.py
"""Handlers de eventos."""
import logging
from events.core import Event, event_bus

logger = logging.getLogger(__name__)


# Registrar handlers
@event_bus.subscribe("order.created")
def send_order_confirmation(event: Event):
    """Envía email de confirmación."""
    order_id = event.data["order_id"]
    customer_email = event.data["customer_email"]
    logger.info(f"Sending confirmation for order {order_id} to {customer_email}")
    # ... enviar email


@event_bus.subscribe("order.created")
def update_inventory(event: Event):
    """Actualiza inventario."""
    items = event.data["items"]
    logger.info(f"Updating inventory for {len(items)} items")
    # ... actualizar stock


@event_bus.subscribe("order.created")
def track_analytics(event: Event):
    """Registra en analytics."""
    logger.info(f"Tracking order analytics")
    # ... enviar a analytics
```

```python
# services/order_service.py
"""Servicio de órdenes con eventos."""
from events.core import Event, event_bus


class OrderService:
    """Servicio que publica eventos al crear órdenes."""
    
    def create_order(self, customer_id: str, items: list) -> Order:
        """
        Crea una orden y publica evento.
        
        Args:
            customer_id: ID del cliente.
            items: Lista de items.
        
        Returns:
            Order: Orden creada.
        """
        # Crear orden
        order = Order(customer_id=customer_id)
        for item in items:
            order.add_item(**item)
        
        # Guardar
        self.repository.save(order)
        
        # Publicar evento
        event_bus.publish(Event(
            type="order.created",
            data={
                "order_id": str(order.id),
                "customer_id": customer_id,
                "customer_email": customer.email,
                "items": items,
                "total": str(order.calculate_total().amount)
            }
        ))
        
        return order
```

---

# Circuit Breaker

## Problema

Cuando un servicio falla, las llamadas se acumulan y pueden crear fallos en cascada.

## Solución

El **Circuit Breaker** corta la conexión después de varios fallos:

```
          ┌───────────────────────────────────────────────────────┐
          │                 Circuit Breaker                        │
          │                                                        │
          │   CLOSED ────► fails ────► OPEN ────► timeout ────►   │
          │      ▲                        │                        │
          │      │                        ▼                        │
          │      └─── success ─── HALF-OPEN                       │
          │                          │                             │
          │                          └── fail ──► OPEN            │
          └───────────────────────────────────────────────────────┘

Estados:
- CLOSED: Funcionando normal, permite llamadas
- OPEN: Circuito abierto, rechaza llamadas inmediatamente
- HALF-OPEN: Prueba si el servicio se recuperó
```

## Implementación

```python
# patterns/circuit_breaker.py
"""Implementación de Circuit Breaker."""
import time
import logging
from enum import Enum
from functools import wraps
from typing import Callable

logger = logging.getLogger(__name__)


class CircuitState(Enum):
    """Estados del circuit breaker."""
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"


class CircuitBreaker:
    """
    Circuit Breaker para proteger llamadas a servicios externos.
    
    Attributes:
        failure_threshold: Fallos antes de abrir.
        recovery_timeout: Segundos antes de probar recuperación.
    """
    
    def __init__(
        self,
        failure_threshold: int = 5,
        recovery_timeout: int = 30
    ):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.last_failure_time = 0
    
    def __call__(self, func: Callable) -> Callable:
        """Decorator para proteger una función."""
        @wraps(func)
        def wrapper(*args, **kwargs):
            return self.call(func, *args, **kwargs)
        return wrapper
    
    def call(self, func: Callable, *args, **kwargs):
        """
        Ejecuta función con protección de circuit breaker.
        
        Args:
            func: Función a ejecutar.
        
        Returns:
            Resultado de la función.
        
        Raises:
            CircuitOpenError: Si el circuito está abierto.
        """
        if self.state == CircuitState.OPEN:
            if self._should_attempt_reset():
                self.state = CircuitState.HALF_OPEN
                logger.info("Circuit entering half-open state")
            else:
                raise CircuitOpenError("Circuit is open")
        
        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise
    
    def _should_attempt_reset(self) -> bool:
        """Verifica si es hora de probar recuperación."""
        return time.time() - self.last_failure_time >= self.recovery_timeout
    
    def _on_success(self):
        """Maneja llamada exitosa."""
        if self.state == CircuitState.HALF_OPEN:
            logger.info("Circuit closing after successful call")
        self.state = CircuitState.CLOSED
        self.failure_count = 0
    
    def _on_failure(self):
        """Maneja fallo."""
        self.failure_count += 1
        self.last_failure_time = time.time()
        
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN
            logger.warning(f"Circuit opened after {self.failure_count} failures")


class CircuitOpenError(Exception):
    """Excepción cuando el circuito está abierto."""
    pass


# Uso como decorator
circuit = CircuitBreaker(failure_threshold=3, recovery_timeout=60)

@circuit
def call_external_api(endpoint: str) -> dict:
    """Llama a API externa con protección."""
    response = requests.get(endpoint, timeout=5)
    response.raise_for_status()
    return response.json()
```

---

# Cache Aside

## Problema

Consultas repetidas a base de datos son lentas y costosas.

## Solución

**Cache Aside** (Lazy Loading): cachear datos bajo demanda.

```
App ──► Cache HIT? ──► SÍ ──► Retornar dato cacheado
           │
           NO
           │
           ▼
      Query DB ──► Guardar en cache ──► Retornar dato
```

## Implementación

```python
# patterns/cache_aside.py
"""Implementación de Cache Aside con Redis."""
import json
import logging
from typing import Optional, Callable, TypeVar
from functools import wraps
import redis

logger = logging.getLogger(__name__)

T = TypeVar("T")


class CacheAside:
    """
    Cache Aside pattern con Redis.
    
    Attributes:
        redis_client: Cliente de Redis.
        default_ttl: TTL por defecto en segundos.
    """
    
    def __init__(
        self,
        redis_url: str = "redis://localhost:6379",
        default_ttl: int = 3600
    ):
        self.redis = redis.from_url(redis_url)
        self.default_ttl = default_ttl
    
    def get(self, key: str) -> Optional[dict]:
        """
        Obtiene valor del cache.
        
        Args:
            key: Clave del cache.
        
        Returns:
            dict o None si no existe.
        """
        value = self.redis.get(key)
        if value:
            logger.debug(f"Cache HIT: {key}")
            return json.loads(value)
        logger.debug(f"Cache MISS: {key}")
        return None
    
    def set(self, key: str, value: dict, ttl: int = None):
        """
        Guarda valor en cache.
        
        Args:
            key: Clave del cache.
            value: Valor a cachear.
            ttl: Tiempo de vida en segundos.
        """
        ttl = ttl or self.default_ttl
        self.redis.setex(key, ttl, json.dumps(value))
        logger.debug(f"Cache SET: {key} (TTL: {ttl}s)")
    
    def invalidate(self, key: str):
        """Invalida entrada del cache."""
        self.redis.delete(key)
        logger.debug(f"Cache INVALIDATED: {key}")
    
    def cached(
        self,
        key_func: Callable[..., str],
        ttl: int = None
    ):
        """
        Decorator para cachear resultados de funciones.
        
        Args:
            key_func: Función que genera la cache key.
            ttl: Tiempo de vida del cache.
        """
        def decorator(func: Callable[..., T]) -> Callable[..., T]:
            @wraps(func)
            def wrapper(*args, **kwargs) -> T:
                cache_key = key_func(*args, **kwargs)
                
                # Intentar obtener del cache
                cached_value = self.get(cache_key)
                if cached_value is not None:
                    return cached_value
                
                # Cache miss: ejecutar función
                result = func(*args, **kwargs)
                
                # Guardar en cache
                self.set(cache_key, result, ttl)
                
                return result
            return wrapper
        return decorator


# Uso
cache = CacheAside()


@cache.cached(
    key_func=lambda user_id: f"user:{user_id}",
    ttl=300  # 5 minutos
)
def get_user(user_id: int) -> dict:
    """Obtiene usuario con cache."""
    logger.info(f"Fetching user {user_id} from database")
    return db.query("SELECT * FROM users WHERE id = ?", user_id)


# Invalidar al actualizar
def update_user(user_id: int, data: dict):
    """Actualiza usuario e invalida cache."""
    db.execute("UPDATE users SET ... WHERE id = ?", data, user_id)
    cache.invalidate(f"user:{user_id}")
```

---

# Patrones Modernos

## Repository Pattern

```python
from abc import ABC, abstractmethod
from typing import List, Optional


class UserRepository(ABC):
    """Interface para repositorio de usuarios."""
    
    @abstractmethod
    def find_by_id(self, id: int) -> Optional[User]:
        pass
    
    @abstractmethod
    def save(self, user: User) -> User:
        pass
    
    @abstractmethod
    def delete(self, id: int) -> bool:
        pass


class SQLAlchemyUserRepository(UserRepository):
    """Implementación con SQLAlchemy."""
    
    def __init__(self, session):
        self.session = session
    
    def find_by_id(self, id: int) -> Optional[User]:
        return self.session.query(UserModel).get(id)
```

## CQRS (Command Query Responsibility Segregation)

```python
# Separar operaciones de lectura y escritura

# Commands (escritura)
class CreateOrderCommand:
    customer_id: str
    items: List[dict]

class CreateOrderHandler:
    def handle(self, command: CreateOrderCommand) -> str:
        # Crear orden
        return order_id


# Queries (lectura)
class GetOrderQuery:
    order_id: str

class GetOrderHandler:
    def handle(self, query: GetOrderQuery) -> OrderDTO:
        # Leer orden (puede ser de una DB optimizada para lectura)
        return order_dto
```

## Saga Pattern

Para transacciones distribuidas:

```python
class OrderSaga:
    """Saga para proceso de orden."""
    
    steps = [
        ("reserve_inventory", "cancel_inventory"),
        ("process_payment", "refund_payment"),
        ("ship_order", "cancel_shipment"),
    ]
    
    def execute(self, order_data: dict):
        completed_steps = []
        
        try:
            for step, compensate in self.steps:
                getattr(self, step)(order_data)
                completed_steps.append(compensate)
        except Exception as e:
            # Rollback en orden inverso
            for compensate in reversed(completed_steps):
                getattr(self, compensate)(order_data)
            raise
```

---

## Recursos Adicionales

- [Refactoring Guru - Patterns](https://refactoring.guru/design-patterns)
- [Martin Fowler's Blog](https://martinfowler.com/)
- [Microsoft Cloud Patterns](https://docs.microsoft.com/en-us/azure/architecture/patterns/)

---

*"Un patrón es una solución general a un problema recurrente."*
