# Outbox Pattern 📤

> Garantizar entrega de eventos con transacciones.

---

## Problema

```python
# ❌ Problema: no es atómico
async def create_order(order: dict):
    await db.orders.insert(order)  # ✓ Committed
    await queue.publish("order_created", order)  # ✗ Puede fallar
    
# Si publish falla, tenemos inconsistencia
```

---

## Solución: Outbox

```
┌─────────────────────────────────────────────────────────────────┐
│                     Outbox Pattern                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Service ──→ Transaction ──→ Orders table                   │
│                            └──→ Outbox table                   │
│                                                                  │
│  2. Relay ──→ Read Outbox ──→ Publish ──→ Mark delivered       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Implementación

```python
# 1. Guardar en transacción
async def create_order(order: dict):
    async with session.begin():
        # Insert order
        await session.execute(
            orders.insert().values(**order)
        )
        
        # Insert outbox event (misma transacción)
        await session.execute(
            outbox.insert().values(
                id=uuid.uuid4(),
                aggregate_type="order",
                aggregate_id=order["id"],
                event_type="order_created",
                payload=json.dumps(order),
                created_at=datetime.utcnow()
            )
        )


# 2. Relay process (background)
async def outbox_relay():
    while True:
        events = await db.query(
            "SELECT * FROM outbox WHERE delivered = false ORDER BY created_at LIMIT 100"
        )
        
        for event in events:
            try:
                await queue.publish(event.event_type, event.payload)
                await db.execute(
                    "UPDATE outbox SET delivered = true WHERE id = ?",
                    event.id
                )
            except Exception:
                logger.error(f"Failed to publish {event.id}")
        
        await asyncio.sleep(1)
```

---

## CDC Alternative

```python
# Change Data Capture con Debezium
# Lee el transaction log directamente
```

---

## Conceptos Relacionados

- [[Event Sourcing]] - Events
- [[Saga Pattern]] - Distributed
- [[Database Transactions]] - ACID
- [[Software Engineering]] - Índice

---

*"Transactional messaging guarantee."*
