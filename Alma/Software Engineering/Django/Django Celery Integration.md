# Django Celery Integration ⚡

> Tareas asíncronas y programadas con Celery + Django.

---

## Setup

```python
# myproject/celery.py
import os
from celery import Celery

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')

app = Celery('myproject')
app.config_from_object('django.conf:settings', namespace='CELERY')
app.autodiscover_tasks()
```

```python
# settings.py
CELERY_BROKER_URL = 'redis://localhost:6379/0'
CELERY_RESULT_BACKEND = 'redis://localhost:6379/0'
CELERY_ACCEPT_CONTENT = ['json']
CELERY_TASK_SERIALIZER = 'json'
CELERY_TIMEZONE = 'America/Lima'
```

---

## Tasks

```python
# myapp/tasks.py
from celery import shared_task
import logging

logger = logging.getLogger(__name__)

@shared_task(bind=True, max_retries=3, default_retry_delay=60)
def send_email_task(self, user_id, subject, body):
    """Enviar email de forma asíncrona."""
    try:
        user = User.objects.get(id=user_id)
        send_mail(subject, body, 'noreply@example.com', [user.email])
        logger.info("Email sent to user %d", user_id)
    except Exception as exc:
        logger.error("Email failed: %s", exc)
        raise self.retry(exc=exc)

@shared_task
def generate_report(report_type, date_range):
    """Generar reporte pesado."""
    data = aggregate_data(report_type, date_range)
    report = create_pdf(data)
    return report.url
```

---

## Llamar Tasks

```python
# Async (no bloquea)
send_email_task.delay(user.id, "Welcome", "Hello!")

# Con opciones
send_email_task.apply_async(
    args=[user.id, "Welcome", "Hello!"],
    countdown=60,      # Ejecutar en 60 segundos
    expires=3600,      # Expirar en 1 hora
)

# Periodic tasks (celery beat)
from celery.schedules import crontab

app.conf.beat_schedule = {
    'daily-report': {
        'task': 'myapp.tasks.generate_report',
        'schedule': crontab(hour=8, minute=0),
        'args': ('daily', 'yesterday'),
    },
}
```

---

## Conceptos Relacionados

- [[Django ORM Deep Dive]] - ORM en tasks
- [[Django Testing]] - Testing tasks
- [[Celery Task Queues]] - Celery avanzado
- [[Background Tasks FastAPI]] - FastAPI alternativa

---

*"Celery: because some things shouldn't block the request."*
