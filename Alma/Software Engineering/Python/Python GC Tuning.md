# Python GC Tuning 🗑️

> Tuning del Garbage Collector para reducir pausas y mejorar throughput.

---

## Cómo Funciona el GC de Python

Python usa **reference counting** + **cyclic GC** generacional.

| Generación | Objetos | GC Frequency |
|------------|---------|--------------|
| Gen 0 | Nuevos | Muy frecuente |
| Gen 1 | Sobrevivieron Gen 0 | Frecuente |
| Gen 2 | Long-lived | Raro |

---

## Inspeccionar GC

```python
import gc

# Ver thresholds
print(gc.get_threshold())  # (700, 10, 10)
# Gen 0 se ejecuta cada 700 allocs
# Gen 1 cada 10 × Gen 0
# Gen 2 cada 10 × Gen 1

# Estadísticas
print(gc.get_stats())

# Objetos rastreados
print(gc.get_count())  # (count0, count1, count2)
```

---

## Tuning Thresholds

```python
import gc

# Para apps de alto throughput:
# Aumentar thresholds = menos pausas GC, más memoria
gc.set_threshold(50000, 500, 1000)

# Para apps de baja latencia:
# Ejecutar GC en momentos controlados
gc.disable()

# Ejecutar GC manualmente entre requests
def between_requests():
    gc.collect()

# O en intervalos
import threading
def gc_worker():
    while True:
        time.sleep(60)
        gc.collect()

threading.Thread(target=gc_worker, daemon=True).start()
```

---

## Evitar Ciclos

```python
import weakref

# ❌ Ciclo de referencia
class Node:
    def __init__(self):
        self.parent = None
        self.children = []
    
    def add_child(self, child):
        self.children.append(child)
        child.parent = self  # Ciclo!

# ✅ Weak reference rompe el ciclo
class Node:
    def __init__(self):
        self._parent = None
        self.children = []
    
    @property
    def parent(self):
        return self._parent() if self._parent else None
    
    def add_child(self, child):
        self.children.append(child)
        child._parent = weakref.ref(self)  # No cuenta como referencia
```

---

## GC Callbacks

```python
import gc
import logging

logger = logging.getLogger(__name__)

def gc_callback(phase, info):
    """Monitorear GC."""
    if phase == "start":
        logger.debug(f"GC gen {info['generation']} starting")
    elif phase == "stop":
        logger.debug(
            f"GC gen {info['generation']} collected {info['collected']}, "
            f"uncollectable {info['uncollectable']}"
        )

gc.callbacks.append(gc_callback)
```

---

## Conceptos Relacionados

- [[Memory Profiling with Memray]] - Profiling
- [[Python Slots Optimization]] - Reducir objetos
- [[Lazy Evaluation Patterns]] - Reducir allocs

---

*"The best GC tuning is creating fewer objects."*
