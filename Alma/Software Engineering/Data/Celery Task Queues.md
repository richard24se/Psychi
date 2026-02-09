# Celery Task Queues 🥬

> Procesamiento de tareas distribuido en Python.

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                        Celery Architecture                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Producer  →  Broker (Redis/RabbitMQ)  →  Worker  →  Result     │
│  (FastAPI)         ↓                      ↓         (Redis)     │
│              Task Queue              Execute Task                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Setup

```python
# celery_app.py
"""Configuración de Celery."""
from celery import Celery
import os

app = Celery(
    "tasks",
    broker=os.getenv("CELERY_BROKER_URL", "redis://localhost:6379/0"),
    backend=os.getenv("CELERY_RESULT_BACKEND", "redis://localhost:6379/1"),
)

app.conf.update(
    task_serializer="json",
    accept_content=["json"],
    result_serializer="json",
    timezone="UTC",
    enable_utc=True,
    task_track_started=True,
    task_time_limit=300,  # 5 minutos max
    task_soft_time_limit=240,
    worker_prefetch_multiplier=1,
    task_acks_late=True,
)
```

---

## Tasks

```python
# tasks.py
"""Definición de tareas Celery."""
from celery_app import app
from celery import shared_task
import logging
import time

logger = logging.getLogger(__name__)


@app.task(bind=True, max_retries=3, default_retry_delay=60)
def send_email(self, to: str, subject: str, body: str):
    """Envía email con retry automático."""
    try:
        logger.info(f"Sending email to {to}")
        # Enviar email...
        return {"status": "sent", "to": to}
    except Exception as e:
        logger.error(f"Email failed: {e}")
        raise self.retry(exc=e)


@app.task
def process_data(data_id: int):
    """Procesa datos pesados."""
    logger.info(f"Processing data {data_id}")
    time.sleep(10)  # Trabajo pesado
    return {"data_id": data_id, "status": "processed"}


@shared_task(name="tasks.heavy_computation")
def heavy_computation(x: int, y: int) -> int:
    """Cálculo distribuible."""
    return x ** y
```

---

## Chains y Groups

```python
# workflows.py
"""Workflows con Celery."""
from celery import chain, group, chord
from tasks import process_data, send_email


# Chain: Secuencial
workflow = chain(
    process_data.s(1),
    process_data.s(2),
    send_email.s("admin@example.com", "Done", "All processed")
)
result = workflow.apply_async()


# Group: Paralelo
parallel = group(
    process_data.s(1),
    process_data.s(2),
    process_data.s(3),
)
result = parallel.apply_async()


# Chord: Paralelo + Callback
final_workflow = chord(
    [process_data.s(i) for i in range(10)],
    send_email.s("admin@example.com", "Batch Done", "All items processed")
)
result = final_workflow.apply_async()
```

---

## FastAPI Integration

```python
# api.py
"""Integración con FastAPI."""
from fastapi import FastAPI, BackgroundTasks
from tasks import process_data
from celery.result import AsyncResult

app = FastAPI()


@app.post("/process/{data_id}")
async def start_processing(data_id: int):
    """Inicia procesamiento asíncrono."""
    task = process_data.delay(data_id)
    return {"task_id": task.id, "status": "queued"}


@app.get("/status/{task_id}")
async def get_status(task_id: str):
    """Obtiene estado de la tarea."""
    result = AsyncResult(task_id)
    return {
        "task_id": task_id,
        "status": result.status,
        "result": result.result if result.ready() else None,
    }
```

---

## Celery Beat (Scheduling)

```python
# celery_app.py
from celery.schedules import crontab

app.conf.beat_schedule = {
    "cleanup-daily": {
        "task": "tasks.cleanup",
        "schedule": crontab(hour=3, minute=0),
    },
    "health-check": {
        "task": "tasks.health_check",
        "schedule": 60.0,  # Cada 60 segundos
    },
}
```

---

## Conceptos Relacionados

- [[Redis Caching]] - Broker y backend
- [[FastAPI Zero to Hero]] - Integración
- [[AsyncIO Deep Dive]] - Async vs Celery
- [[Software Engineering]] - Índice principal

---

*"Distributed task processing made simple."*
