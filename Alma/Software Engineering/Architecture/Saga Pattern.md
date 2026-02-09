# Saga Pattern 🔄

> Transacciones distribuidas mediante eventos.

---

## Problema

```
┌─────────────────────────────────────────────────────────────────┐
│                 Distributed Transaction Problem                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Order Service ─→ Payment Service ─→ Inventory ─→ Shipping     │
│       ✓               ✓                ✗              ?         │
│                                                                  │
│  ¿Cómo revertir Payment si Inventory falla?                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Saga: Compensating Transactions

```python
from dataclasses import dataclass
from abc import ABC, abstractmethod
from typing import List


class SagaStep(ABC):
    @abstractmethod
    async def execute(self, context: dict) -> dict: ...
    
    @abstractmethod
    async def compensate(self, context: dict) -> None: ...


class CreateOrderStep(SagaStep):
    async def execute(self, context):
        order = await order_service.create(context['order_data'])
        return {'order_id': order.id}
    
    async def compensate(self, context):
        await order_service.cancel(context['order_id'])


class ProcessPaymentStep(SagaStep):
    async def execute(self, context):
        payment = await payment_service.charge(context['payment_data'])
        return {'payment_id': payment.id}
    
    async def compensate(self, context):
        await payment_service.refund(context['payment_id'])
```

---

## Orchestrator

```python
class SagaOrchestrator:
    def __init__(self, steps: List[SagaStep]):
        self.steps = steps
    
    async def execute(self, context: dict):
        completed = []
        
        try:
            for step in self.steps:
                result = await step.execute(context)
                context.update(result)
                completed.append(step)
        
        except Exception as e:
            # Compensate in reverse order
            for step in reversed(completed):
                await step.compensate(context)
            raise
        
        return context


# Uso
saga = SagaOrchestrator([
    CreateOrderStep(),
    ProcessPaymentStep(),
    ReserveInventoryStep(),
    ScheduleShippingStep()
])

await saga.execute({'order_data': {...}})
```

---

## Conceptos Relacionados

- [[Event Sourcing]] - Eventos
- [[CQRS Pattern]] - CQRS
- [[Microservices Patterns]] - Patrones
- [[Software Engineering]] - Índice

---

*"Undo what you did, step by step."*
