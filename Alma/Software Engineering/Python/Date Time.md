# Date Time Python 📅

> Manejo de fechas y tiempos.

---

## datetime

```python
from datetime import datetime, date, time, timedelta


# Ahora
now = datetime.now()
utc_now = datetime.utcnow()

# Crear
dt = datetime(2024, 1, 15, 10, 30, 0)
d = date(2024, 1, 15)
t = time(10, 30, 0)

# Componentes
now.year, now.month, now.day
now.hour, now.minute, now.second
```

---

## Formato

```python
# datetime → string
formatted = now.strftime("%Y-%m-%d %H:%M:%S")
formatted = now.strftime("%d/%m/%Y")

# string → datetime
dt = datetime.strptime("2024-01-15", "%Y-%m-%d")

# ISO format
iso = now.isoformat()  # "2024-01-15T10:30:00"
dt = datetime.fromisoformat(iso)
```

---

## timedelta

```python
from datetime import timedelta


# Diferencias
delta = timedelta(days=7, hours=3)
future = now + delta
past = now - delta

# Entre fechas
diff = date2 - date1
print(diff.days)  # Días entre fechas
```

---

## Timezone

```python
from datetime import timezone
from zoneinfo import ZoneInfo  # Python 3.9+


# UTC
utc_dt = datetime.now(timezone.utc)

# Timezone específico
lima = ZoneInfo("America/Lima")
local_dt = datetime.now(lima)

# Convertir
utc_dt = local_dt.astimezone(timezone.utc)
```

---

## Best Practices

```python
# Siempre usar UTC internamente
created_at = datetime.now(timezone.utc)

# Convertir a local solo para display
local_time = created_at.astimezone(ZoneInfo("America/Lima"))
```

---

## Conceptos Relacionados

- [[Pydantic Deep Dive]] - Validation
- [[PostgreSQL Advanced]] - DB timestamps
- [[Logging Best Practices]] - Timestamps
- [[Software Engineering]] - Índice

---

*"Store UTC, display local."*
