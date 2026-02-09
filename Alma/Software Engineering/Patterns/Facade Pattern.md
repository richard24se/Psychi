# Facade Pattern 🏛️

> Interfaz simple para sistemas complejos.

---

## Problema

```python
# ❌ Cliente debe conocer múltiples subsistemas
auth = AuthService()
billing = BillingService()
database = DatabaseService()
email = EmailService()

auth.validate(user)
billing.process_payment(amount)
database.save_order(order)
email.send_confirmation(user.email)
```

---

## Solución

```python
class OrderFacade:
    """Fachada que simplifica el proceso de orden."""
    
    def __init__(self):
        self.auth = AuthService()
        self.billing = BillingService()
        self.database = DatabaseService()
        self.email = EmailService()
    
    def place_order(self, user, order, payment):
        """Método simple que orquesta todo."""
        # Validar usuario
        if not self.auth.validate(user):
            raise AuthError("Invalid user")
        
        # Procesar pago
        transaction = self.billing.process_payment(payment)
        
        # Guardar orden
        order.transaction_id = transaction.id
        self.database.save_order(order)
        
        # Notificar
        self.email.send_confirmation(user.email, order)
        
        return order


# Cliente simple
facade = OrderFacade()
order = facade.place_order(user, order, payment)
```

---

## FastAPI Example

```python
# api/endpoints.py
from services.order_facade import OrderFacade

facade = OrderFacade()


@app.post("/orders")
async def create_order(request: OrderRequest):
    # Una línea en vez de múltiples llamadas
    return await facade.place_order(
        request.user,
        request.order,
        request.payment
    )
```

---

## Conceptos Relacionados

- [[Adapter Pattern]] - Convertir interfaces
- [[Clean Architecture]] - Capas
- [[API Gateway Pattern]] - Gateway
- [[Software Engineering]] - Índice

---

*"Simple interface, complex system."*
