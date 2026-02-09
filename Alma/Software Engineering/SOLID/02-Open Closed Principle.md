# Open/Closed Principle (OCP) 🔓

> "Las entidades de software deben estar abiertas para extensión, pero cerradas para modificación." - Bertrand Meyer

---

## Contenido

1. [El Principio](#el-principio)
2. [El Problema](#el-problema)
3. [La Solución](#la-solución)
4. [Patrones para OCP](#patrones-para-ocp)
5. [Ejemplos Prácticos](#ejemplos-prácticos)

---

## El Principio

**OCP** significa que deberías poder agregar nuevas funcionalidades sin modificar código existente.

```
┌─────────────────────────────────────────────────────────────┐
│                    VIOLANDO OCP                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Nuevo requerimiento → Modificar código existente          │
│                      → Riesgo de romper funcionalidad      │
│                      → Necesita re-testing completo        │
│                                                             │
└─────────────────────────────────────────────────────────────┘

                          vs

┌─────────────────────────────────────────────────────────────┐
│                    APLICANDO OCP                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Nuevo requerimiento → Agregar nueva clase                 │
│                      → Código existente intacto            │
│                      → Solo testing de lo nuevo            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## El Problema

### ❌ Violación de OCP

```python
# payment_processor.py
"""Procesador de pagos que viola OCP."""
import logging

logger = logging.getLogger(__name__)


class PaymentProcessor:
    """
    Procesa pagos - VIOLA OCP.
    
    Cada nuevo método de pago requiere modificar esta clase.
    """
    
    def process(self, payment_type: str, amount: float) -> dict:
        """
        Procesa pago según el tipo.
        
        Args:
            payment_type: Tipo de pago.
            amount: Monto a cobrar.
        
        Returns:
            dict: Resultado del pago.
        """
        # ❌ Cada nuevo tipo = modificar este método
        if payment_type == "credit_card":
            logger.info("Procesando tarjeta de crédito")
            return self._process_credit_card(amount)
        
        elif payment_type == "paypal":
            logger.info("Procesando PayPal")
            return self._process_paypal(amount)
        
        elif payment_type == "bitcoin":
            # ❌ Agregado después - modificación!
            logger.info("Procesando Bitcoin")
            return self._process_bitcoin(amount)
        
        elif payment_type == "apple_pay":
            # ❌ Agregado después - otra modificación!
            logger.info("Procesando Apple Pay")
            return self._process_apple_pay(amount)
        
        else:
            raise ValueError(f"Tipo de pago no soportado: {payment_type}")
    
    def _process_credit_card(self, amount: float) -> dict:
        # Lógica de tarjeta de crédito
        return {"status": "success", "method": "credit_card"}
    
    def _process_paypal(self, amount: float) -> dict:
        # Lógica de PayPal
        return {"status": "success", "method": "paypal"}
    
    def _process_bitcoin(self, amount: float) -> dict:
        # Lógica de Bitcoin
        return {"status": "success", "method": "bitcoin"}
    
    def _process_apple_pay(self, amount: float) -> dict:
        # Lógica de Apple Pay
        return {"status": "success", "method": "apple_pay"}
```

---

## La Solución

### ✅ Aplicando OCP con Strategy Pattern

```python
# payment/protocols.py
"""Protocolo para procesadores de pago."""
from typing import Protocol
from dataclasses import dataclass


@dataclass
class PaymentResult:
    """Resultado de un pago."""
    success: bool
    transaction_id: str
    method: str
    message: str


class PaymentMethod(Protocol):
    """
    Protocolo para métodos de pago.
    
    Cada método de pago implementa esta interface.
    """
    
    @property
    def name(self) -> str:
        """Nombre del método de pago."""
        ...
    
    def process(self, amount: float) -> PaymentResult:
        """
        Procesa el pago.
        
        Args:
            amount: Monto a cobrar.
        
        Returns:
            PaymentResult: Resultado del pago.
        """
        ...
```

```python
# payment/methods/credit_card.py
"""Procesador de tarjetas de crédito."""
import logging
from uuid import uuid4
from payment.protocols import PaymentMethod, PaymentResult

logger = logging.getLogger(__name__)


class CreditCardPayment(PaymentMethod):
    """
    Procesa pagos con tarjeta de crédito.
    
    Implementa PaymentMethod - cerrado a modificación.
    """
    
    def __init__(self, api_key: str):
        self.api_key = api_key
    
    @property
    def name(self) -> str:
        return "credit_card"
    
    def process(self, amount: float) -> PaymentResult:
        """
        Procesa pago con tarjeta.
        
        Args:
            amount: Monto a cobrar.
        
        Returns:
            PaymentResult: Resultado del pago.
        """
        logger.info(f"Procesando ${amount} con tarjeta de crédito")
        
        # Llamar a API de procesador de tarjetas
        # stripe.charges.create(amount=amount, ...)
        
        return PaymentResult(
            success=True,
            transaction_id=str(uuid4()),
            method=self.name,
            message="Pago procesado exitosamente"
        )
```

```python
# payment/methods/paypal.py
"""Procesador de PayPal."""
import logging
from uuid import uuid4
from payment.protocols import PaymentMethod, PaymentResult

logger = logging.getLogger(__name__)


class PayPalPayment(PaymentMethod):
    """Procesa pagos con PayPal."""
    
    def __init__(self, client_id: str, client_secret: str):
        self.client_id = client_id
        self.client_secret = client_secret
    
    @property
    def name(self) -> str:
        return "paypal"
    
    def process(self, amount: float) -> PaymentResult:
        """Procesa pago con PayPal."""
        logger.info(f"Procesando ${amount} con PayPal")
        
        # Llamar a PayPal API
        # paypal.Order.create(...)
        
        return PaymentResult(
            success=True,
            transaction_id=str(uuid4()),
            method=self.name,
            message="Pago PayPal completado"
        )
```

```python
# payment/methods/crypto.py
"""Procesador de criptomonedas - EXTENSIÓN sin modificar código existente."""
import logging
from uuid import uuid4
from payment.protocols import PaymentMethod, PaymentResult

logger = logging.getLogger(__name__)


class CryptoPayment(PaymentMethod):
    """
    Procesa pagos con criptomonedas.
    
    ✅ Nueva funcionalidad agregada SIN modificar código existente!
    """
    
    def __init__(self, wallet_address: str, network: str = "ethereum"):
        self.wallet_address = wallet_address
        self.network = network
    
    @property
    def name(self) -> str:
        return f"crypto_{self.network}"
    
    def process(self, amount: float) -> PaymentResult:
        """Procesa pago con crypto."""
        logger.info(f"Procesando ${amount} en {self.network}")
        
        # Verificar transacción en blockchain
        # web3.eth.getTransaction(...)
        
        return PaymentResult(
            success=True,
            transaction_id=str(uuid4()),
            method=self.name,
            message=f"Pago crypto recibido en {self.network}"
        )
```

```python
# payment/processor.py
"""Procesador de pagos principal - Cerrado a modificación."""
import logging
from typing import Dict
from payment.protocols import PaymentMethod, PaymentResult

logger = logging.getLogger(__name__)


class PaymentProcessor:
    """
    Orquesta procesamiento de pagos.
    
    ✅ CERRADO a modificación - no cambia cuando agregamos nuevos
       métodos de pago.
    ✅ ABIERTO a extensión - acepta cualquier PaymentMethod.
    """
    
    def __init__(self):
        self._methods: Dict[str, PaymentMethod] = {}
    
    def register(self, method: PaymentMethod) -> None:
        """
        Registra un método de pago.
        
        Args:
            method: Implementación de PaymentMethod.
        """
        self._methods[method.name] = method
        logger.info(f"Método de pago registrado: {method.name}")
    
    def process(self, method_name: str, amount: float) -> PaymentResult:
        """
        Procesa un pago.
        
        Args:
            method_name: Nombre del método a usar.
            amount: Monto a cobrar.
        
        Returns:
            PaymentResult: Resultado del pago.
        
        Raises:
            ValueError: Si el método no está registrado.
        """
        if method_name not in self._methods:
            logger.error(f"Método no encontrado: {method_name}")
            raise ValueError(f"Método de pago no soportado: {method_name}")
        
        method = self._methods[method_name]
        logger.info(f"Procesando pago de ${amount} con {method_name}")
        
        return method.process(amount)


# Uso
processor = PaymentProcessor()

# Registrar métodos
processor.register(CreditCardPayment(api_key="sk_test_xxx"))
processor.register(PayPalPayment("client_id", "secret"))
processor.register(CryptoPayment(wallet_address="0x..."))  # ✅ Extensión!

# Procesar
result = processor.process("credit_card", 99.99)
```

---

## Patrones para OCP

| Patrón | Uso | Ejemplo |
|--------|-----|---------|
| **Strategy** | Algoritmos intercambiables | Métodos de pago |
| **Template Method** | Pasos fijos, detalles variables | Generadores de reportes |
| **Decorator** | Agregar comportamiento | Logging, caching |
| **Factory** | Crear objetos sin especificar clase | Conexiones a BD |

---

## Beneficios

1. **Estabilidad**: Código probado no se modifica
2. **Escalabilidad**: Agregar features sin riesgo
3. **Testabilidad**: Nuevas clases = nuevos tests aislados
4. **Flexibilidad**: Comportamiento configurable en runtime

---

## Conceptos Relacionados

- [[01-Single Responsibility Principle]] - Principio anterior
- [[03-Liskov Substitution Principle]] - Siguiente principio
- [[Strategy Pattern]] - Patrón clave para OCP
- [[05-Dependency Inversion Principle]] - Depender de abstracciones
- [[Factory Pattern]] - Crear instancias sin acoplar

---

*"Software entities should be open for extension, but closed for modification."*
