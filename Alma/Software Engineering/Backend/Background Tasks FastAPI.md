# Background Tasks FastAPI ⏳

> Tareas en segundo plano sin Celery.

---

## BackgroundTasks

```python
from fastapi import BackgroundTasks


def send_email(email: str, message: str):
    # Esta función corre después de la respuesta
    smtp_client.send(email, message)


@app.post("/register")
async def register(
    user: UserCreate,
    background_tasks: BackgroundTasks
):
    # Crear usuario
    new_user = await create_user(user)
    
    # Agregar tarea en background
    background_tasks.add_task(
        send_email,
        new_user.email,
        "Welcome to our platform!"
    )
    
    # Respuesta inmediata
    return {"status": "registered"}
```

---

## Multiple Tasks

```python
@app.post("/order")
async def create_order(
    order: OrderCreate,
    background_tasks: BackgroundTasks
):
    new_order = await save_order(order)
    
    # Múltiples tareas
    background_tasks.add_task(send_confirmation, new_order.id)
    background_tasks.add_task(update_inventory, new_order.items)
    background_tasks.add_task(notify_warehouse, new_order.id)
    
    return new_order
```

---

## Async Tasks

```python
async def async_process(data: dict):
    await asyncio.sleep(5)
    await db.update(data)


@app.post("/process")
async def process(data: dict, background_tasks: BackgroundTasks):
    background_tasks.add_task(async_process, data)
    return {"status": "processing"}
```

---

## vs Celery

| BackgroundTasks | Celery |
|-----------------|--------|
| Simple, in-process | Distributed |
| Short tasks | Long tasks |
| No persistence | Task queue |
| Single server | Multiple workers |

---

## Conceptos Relacionados

- [[Celery Task Queues]] - Heavy tasks
- [[FastAPI Zero to Hero]] - FastAPI
- [[AsyncIO Deep Dive]] - Async
- [[Software Engineering]] - Índice

---

*"Quick tasks after response."*
