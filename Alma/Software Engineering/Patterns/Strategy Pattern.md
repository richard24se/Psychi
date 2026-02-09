# Strategy Pattern 🎯

> Define familia de algoritmos intercambiables en runtime.

---

## Problema

```python
# ❌ Switch/if gigante
class PaymentProcessor:
    def process(self, amount: float, method: str):
        if method == "credit_card":
            # 50 líneas de lógica
            pass
        elif method == "paypal":
            # 40 líneas de lógica
            pass
        elif method == "crypto":
            # 60 líneas de lógica
            pass
        # Cada nuevo método agrega más código aquí
```

---

## Solución

```python
# strategy.py
"""Strategy pattern para pagos."""
from abc import ABC, abstractmethod
from dataclasses import dataclass
import logging

logger = logging.getLogger(__name__)


@dataclass
class PaymentResult:
    success: bool
    transaction_id: str
    message: str


class PaymentStrategy(ABC):
    """Estrategia de pago base."""
    
    @abstractmethod
    def process(self, amount: float) -> PaymentResult:
        """Procesa el pago."""
        pass
    
    @abstractmethod
    def refund(self, transaction_id: str) -> bool:
        """Reembolsa el pago."""
        pass


class CreditCardStrategy(PaymentStrategy):
    """Pago con tarjeta de crédito."""
    
    def __init__(self, card_number: str, cvv: str):
        self.card_number = card_number
        self.cvv = cvv
    
    def process(self, amount: float) -> PaymentResult:
        logger.info(f"Processing ${amount} via credit card")
        # Lógica de tarjeta
        return PaymentResult(True, "cc_123", "Approved")
    
    def refund(self, transaction_id: str) -> bool:
        logger.info(f"Refunding {transaction_id}")
        return True


class PayPalStrategy(PaymentStrategy):
    """Pago con PayPal."""
    
    def __init__(self, email: str):
        self.email = email
    
    def process(self, amount: float) -> PaymentResult:
        logger.info(f"Processing ${amount} via PayPal to {self.email}")
        return PaymentResult(True, "pp_456", "PayPal approved")
    
    def refund(self, transaction_id: str) -> bool:
        return True


class CryptoStrategy(PaymentStrategy):
    """Pago con crypto."""
    
    def __init__(self, wallet_address: str):
        self.wallet = wallet_address
    
    def process(self, amount: float) -> PaymentResult:
        logger.info(f"Processing ${amount} via crypto")
        return PaymentResult(True, "btc_789", "Crypto confirmed")
    
    def refund(self, transaction_id: str) -> bool:
        return False  # Crypto no reembolsable


# Contexto que usa la estrategia
class PaymentProcessor:
    """Procesador de pagos con estrategia intercambiable."""
    
    def __init__(self, strategy: PaymentStrategy):
        self._strategy = strategy
    
    def set_strategy(self, strategy: PaymentStrategy):
        """Cambia estrategia en runtime."""
        self._strategy = strategy
    
    def checkout(self, amount: float) -> PaymentResult:
        """Procesa checkout con estrategia actual."""
        return self._strategy.process(amount)


# Uso
processor = PaymentProcessor(CreditCardStrategy("4111...", "123"))
result = processor.checkout(99.99)

# Cambiar estrategia en runtime
processor.set_strategy(PayPalStrategy("user@email.com"))
result2 = processor.checkout(49.99)
```

---

## Con Funciones (Más Pythonic)

```python
# functional_strategy.py
"""Strategy con funciones."""
from typing import Callable


PaymentFunc = Callable[[float], PaymentResult]


def credit_card_payment(amount: float) -> PaymentResult:
    return PaymentResult(True, "cc_123", f"Charged ${amount}")


def paypal_payment(amount: float) -> PaymentResult:
    return PaymentResult(True, "pp_456", f"PayPal ${amount}")


class PaymentProcessor:
    def __init__(self, strategy: PaymentFunc):
        self.strategy = strategy
    
    def checkout(self, amount: float) -> PaymentResult:
        return self.strategy(amount)


# Uso con lambdas
processor = PaymentProcessor(credit_card_payment)
processor.strategy = paypal_payment  # Cambio fácil
```

---

## Conceptos Relacionados

- [[Factory Pattern]] - Crear estrategias
- [[Open Closed Principle]] - Extensibilidad
- [[Dependency Inversion Principle]] - Abstracciones
- [[Software Engineering]] - Índice principal

---

*"Define algorithms, encapsulate them, make them interchangeable."*
