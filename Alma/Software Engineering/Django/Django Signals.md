# Django Signals 📡

> Sistema de eventos para desacoplar componentes en Django.

---

## Signals Built-in

| Signal | Cuándo |
|--------|--------|
| `pre_save` | Antes de `model.save()` |
| `post_save` | Después de `model.save()` |
| `pre_delete` | Antes de `model.delete()` |
| `post_delete` | Después de `model.delete()` |
| `m2m_changed` | Cambio en ManyToMany |
| `request_started` | Inicio de request HTTP |
| `request_finished` | Fin de request HTTP |

---

## Receptor Básico

```python
from django.db.models.signals import post_save
from django.dispatch import receiver

@receiver(post_save, sender=User)
def create_user_profile(sender, instance, created, **kwargs):
    """Crear perfil cuando se crea un usuario."""
    if created:
        Profile.objects.create(user=instance)

@receiver(post_save, sender=Order)
def notify_order_created(sender, instance, created, **kwargs):
    """Notificar cuando se crea una orden."""
    if created:
        send_notification(instance.user, f"Orden {instance.id} creada")
```

---

## Registrar en AppConfig

```python
# myapp/apps.py
class MyAppConfig(AppConfig):
    name = 'myapp'
    
    def ready(self):
        import myapp.signals  # Importar módulo de signals
```

---

## Custom Signals

```python
from django.dispatch import Signal

# Definir
payment_completed = Signal()  # Argumentos: ['order', 'amount']

# Emitir
def process_payment(order):
    # ... procesar pago
    payment_completed.send(
        sender=order.__class__,
        order=order,
        amount=order.total,
    )

# Recibir
@receiver(payment_completed)
def update_inventory(sender, order, amount, **kwargs):
    for item in order.items.all():
        item.product.stock -= item.quantity
        item.product.save()
```

---

## Cuándo Usar y No Usar

| ✅ Usar | ❌ No usar |
|---------|-----------|
| Crear recursos relacionados | Lógica de negocio core |
| Notificaciones | Workflows complejos |
| Logging/auditoría | Operaciones que dependen de orden |
| Cache invalidation | Side effects críticos |

> [!WARNING]
> Los signals hacen el flujo difícil de seguir. Preferir métodos explícitos para lógica de negocio.

---

## Conceptos Relacionados

- [[Django ORM Deep Dive]] - ORM
- [[Django Middleware]] - Middleware
- [[Event-Driven Architecture]] - Eventos

---

*"Signals: úsalos para desacoplar, no para esconder lógica."*
