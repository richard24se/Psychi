# Celery Task Queue 📬

> Procesamiento asíncrono con Celery.

---

## Configuración

```python
from celery import Celery

app = Celery('tasks', broker='redis://localhost:6379/0', backend='redis://localhost:6379/1')
app.config_from_object('celeryconfig')

@app.task(bind=True, max_retries=3, default_retry_delay=60)
def send_email(self, to: str, subject: str, body: str):
    try:
        mail.send(to=to, subject=subject, body=body)
    except ConnectionError as exc:
        raise self.retry(exc=exc)
```

---

## Scheduling

```python
from celery.schedules import crontab

app.conf.beat_schedule = {
    'cleanup-daily': {
        'task': 'tasks.cleanup_old_records',
        'schedule': crontab(hour=2, minute=0),
    },
    'report-weekly': {
        'task': 'tasks.generate_report',
        'schedule': crontab(day_of_week=1, hour=8),
    },
}
```

---

## Conceptos Relacionados

- [[Redis Data Structures]] - Redis
- [[Django Celery]] - Django + Celery
- [[Apache Kafka Fundamentals]] - Kafka

---

*"Celery: distributed task processing."*
