# Cron Jobs and Scheduling ⏰

> Programación de tareas: cron, systemd timers, scheduling.

---

## Cron Syntax

```
┌─── minute (0-59)
│ ┌─── hour (0-23)
│ │ ┌─── day of month (1-31)
│ │ │ ┌─── month (1-12)
│ │ │ │ ┌─── day of week (0-6, 0=Sun)
│ │ │ │ │
* * * * *  command

# Examples
0 2 * * *     # Daily at 2:00 AM
*/5 * * * *   # Every 5 minutes
0 9 * * 1-5   # Weekdays at 9:00 AM
0 0 1 * *     # First day of month at midnight
```

---

## Python APScheduler

```python
from apscheduler.schedulers.asyncio import AsyncIOScheduler

scheduler = AsyncIOScheduler()

@scheduler.scheduled_job('cron', hour=2, minute=0)
async def nightly_cleanup():
    await cleanup_old_records()

@scheduler.scheduled_job('interval', minutes=5)
async def health_check():
    await check_services()

scheduler.start()
```

---

## Conceptos Relacionados

- [[Celery Task Queue]] - Celery
- [[Apache Airflow]] - Airflow
- [[Linux Essential Commands]] - Linux

---

*"Automate the repetitive, focus on the creative."*
