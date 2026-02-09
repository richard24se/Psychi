# Dependency Inversion Principle (DIP) 🔌

> "Depende de abstracciones, no de concreciones." - Robert C. Martin

---

## Contenido

1. [El Principio](#el-principio)
2. [El Problema](#el-problema)
3. [La Solución](#la-solución)
4. [Dependency Injection](#dependency-injection)

---

## El Principio

**DIP** tiene dos partes:
1. **Módulos de alto nivel** no deben depender de módulos de bajo nivel. Ambos deben depender de abstracciones.
2. **Abstracciones** no deben depender de detalles. Detalles deben depender de abstracciones.

```
┌─────────────────────────────────────────────────────────────┐
│                   SIN DIP                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   OrderService ──────► MySQLDatabase                        │
│        │                    (concreto)                      │
│        │                                                    │
│   ❌ Alto nivel depende de bajo nivel                       │
│   ❌ Cambiar BD = cambiar OrderService                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                   CON DIP                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   OrderService ──────► DatabaseInterface ◄────── MySQLDB    │
│        │                  (abstracción)          PostgresDB │
│        │                                         MongoDB    │
│                                                             │
│   ✅ Alto nivel depende de abstracción                      │
│   ✅ Cambiar BD = solo nueva implementación                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## El Problema

### ❌ Dependencia Directa

```python
# order_service_bad.py
"""Servicio que viola DIP - depende de implementación concreta."""
import mysql.connector
import logging

logger = logging.getLogger(__name__)


class MySQLDatabase:
    """Base de datos MySQL concreta."""
    
    def __init__(self, host: str, user: str, password: str):
        self.connection = mysql.connector.connect(
            host=host,
            user=user,
            password=password
        )
    
    def save_order(self, order: dict) -> int:
        cursor = self.connection.cursor()
        cursor.execute(
            "INSERT INTO orders (customer, total) VALUES (%s, %s)",
            (order["customer"], order["total"])
        )
        self.connection.commit()
        return cursor.lastrowid


class OrderService:
    """
    Servicio de órdenes - VIOLA DIP.
    
    ❌ Depende directamente de MySQLDatabase (concreto).
    ❌ Imposible usar otra base de datos.
    ❌ Difícil de testear sin MySQL real.
    """
    
    def __init__(self, host: str, user: str, password: str):
        # ❌ Crea la dependencia internamente
        self.database = MySQLDatabase(host, user, password)
    
    def create_order(self, customer: str, items: list) -> int:
        """Crea una orden."""
        total = sum(item["price"] for item in items)
        order = {"customer": customer, "total": total}
        
        # ❌ Acoplado a MySQL específicamente
        order_id = self.database.save_order(order)
        logger.info(f"Order {order_id} created in MySQL")
        
        return order_id
```

---

## La Solución

### ✅ Inversión de Dependencias

```python
# protocols/repository.py
"""Abstracciones para repositorios."""
from typing import Protocol
from dataclasses import dataclass


@dataclass
class Order:
    """Entidad de orden."""
    id: int = 0
    customer: str = ""
    total: float = 0.0


class OrderRepository(Protocol):
    """
    Abstracción para persistencia de órdenes.
    
    ✅ Interface que define el contrato.
    """
    
    def save(self, order: Order) -> int:
        """
        Guarda una orden.
        
        Args:
            order: Orden a guardar.
        
        Returns:
            int: ID de la orden creada.
        """
        ...
    
    def find_by_id(self, order_id: int) -> Order | None:
        """Busca orden por ID."""
        ...
```

```python
# repositories/mysql_repository.py
"""Implementación MySQL del repositorio."""
import mysql.connector
import logging
from protocols.repository import OrderRepository, Order

logger = logging.getLogger(__name__)


class MySQLOrderRepository(OrderRepository):
    """
    Repositorio MySQL.
    
    ✅ Implementa la abstracción OrderRepository.
    """
    
    def __init__(self, host: str, user: str, password: str, database: str):
        self.connection = mysql.connector.connect(
            host=host,
            user=user,
            password=password,
            database=database
        )
        logger.info("Connected to MySQL")
    
    def save(self, order: Order) -> int:
        """Guarda orden en MySQL."""
        cursor = self.connection.cursor()
        cursor.execute(
            "INSERT INTO orders (customer, total) VALUES (%s, %s)",
            (order.customer, order.total)
        )
        self.connection.commit()
        order_id = cursor.lastrowid
        logger.info(f"Order saved to MySQL with ID: {order_id}")
        return order_id
    
    def find_by_id(self, order_id: int) -> Order | None:
        """Busca orden en MySQL."""
        cursor = self.connection.cursor(dictionary=True)
        cursor.execute("SELECT * FROM orders WHERE id = %s", (order_id,))
        row = cursor.fetchone()
        return Order(**row) if row else None
```

```python
# repositories/postgres_repository.py
"""Implementación PostgreSQL del repositorio."""
import psycopg2
import logging
from protocols.repository import OrderRepository, Order

logger = logging.getLogger(__name__)


class PostgresOrderRepository(OrderRepository):
    """
    Repositorio PostgreSQL.
    
    ✅ Otra implementación de la misma abstracción.
    """
    
    def __init__(self, connection_string: str):
        self.connection = psycopg2.connect(connection_string)
        logger.info("Connected to PostgreSQL")
    
    def save(self, order: Order) -> int:
        """Guarda orden en PostgreSQL."""
        cursor = self.connection.cursor()
        cursor.execute(
            "INSERT INTO orders (customer, total) VALUES (%s, %s) RETURNING id",
            (order.customer, order.total)
        )
        order_id = cursor.fetchone()[0]
        self.connection.commit()
        logger.info(f"Order saved to Postgres with ID: {order_id}")
        return order_id
    
    def find_by_id(self, order_id: int) -> Order | None:
        cursor = self.connection.cursor()
        cursor.execute("SELECT * FROM orders WHERE id = %s", (order_id,))
        row = cursor.fetchone()
        return Order(*row) if row else None
```

```python
# services/order_service.py
"""Servicio de órdenes que cumple DIP."""
import logging
from protocols.repository import OrderRepository, Order

logger = logging.getLogger(__name__)


class OrderService:
    """
    Servicio de órdenes.
    
    ✅ Depende de abstracción (OrderRepository).
    ✅ Funciona con cualquier implementación.
    ✅ Fácil de testear con mock.
    """
    
    def __init__(self, repository: OrderRepository):
        # ✅ Recibe la dependencia por constructor (Dependency Injection)
        self.repository = repository
    
    def create_order(self, customer: str, items: list) -> int:
        """
        Crea una orden.
        
        Args:
            customer: Nombre del cliente.
            items: Lista de items con precio.
        
        Returns:
            int: ID de la orden creada.
        """
        total = sum(item["price"] for item in items)
        order = Order(customer=customer, total=total)
        
        # ✅ Usa la abstracción, no sabe qué BD hay detrás
        order_id = self.repository.save(order)
        logger.info(f"Order created: {order_id}")
        
        return order_id


# Uso - Inyección de dependencias
# Producción con MySQL
mysql_repo = MySQLOrderRepository("localhost", "user", "pass", "shop")
service = OrderService(mysql_repo)

# O con PostgreSQL - ¡mismo servicio!
postgres_repo = PostgresOrderRepository("postgresql://localhost/shop")
service = OrderService(postgres_repo)
```

---

## Dependency Injection

### Tipos de Inyección

```python
# dependency_injection.py
"""Patrones de inyección de dependencias."""
from protocols.repository import OrderRepository


# 1. Constructor Injection (recomendado)
class OrderServiceConstructor:
    """Inyección por constructor."""
    
    def __init__(self, repository: OrderRepository):
        self.repository = repository


# 2. Setter Injection
class OrderServiceSetter:
    """Inyección por setter."""
    
    def __init__(self):
        self._repository = None
    
    def set_repository(self, repository: OrderRepository):
        self._repository = repository


# 3. Interface Injection
class RepositoryAware:
    """Interface para inyección."""
    
    def inject_repository(self, repository: OrderRepository):
        ...


# Contenedor simple de DI
class DIContainer:
    """Contenedor de dependencias."""
    
    def __init__(self):
        self._services = {}
    
    def register(self, interface: type, implementation):
        """Registra implementación para interface."""
        self._services[interface] = implementation
    
    def resolve(self, interface: type):
        """Resuelve implementación de interface."""
        return self._services[interface]


# Uso del contenedor
container = DIContainer()
container.register(OrderRepository, MySQLOrderRepository(...))

repo = container.resolve(OrderRepository)
service = OrderService(repo)
```

---

## Beneficios

| Beneficio | Descripción |
|-----------|-------------|
| **Testabilidad** | Fácil inyectar mocks |
| **Flexibilidad** | Cambiar implementaciones sin modificar código |
| **Bajo acoplamiento** | Módulos independientes |
| **Mantenibilidad** | Cambios aislados |

---

## Conceptos Relacionados

- [[04-Interface Segregation Principle]] - Principio anterior
- [[01-Single Responsibility Principle]] - Clases enfocadas
- [[Repository Pattern]] - Abstracción de datos
- [[Factory Pattern]] - Crear instancias
- [[Clean Architecture]] - Capas y dependencias
- [[Software Engineering]] - Índice principal

---

*"High-level modules should not depend on low-level modules. Both should depend on abstractions."*
