# Python GIL Explained 🔒

> Global Interpreter Lock y sus implicaciones.

---

## ¿Qué es el GIL?

```
┌─────────────────────────────────────────────────────────────────┐
│                         Python GIL                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Thread 1  Thread 2  Thread 3                                   │
│     │         │         │                                       │
│     ▼         │         │                                       │
│  [RUNNING]   WAIT     WAIT    ← Solo 1 thread ejecuta Python   │
│     │         │         │                                       │
│     └─────────▼─────────┘                                       │
│            [RUNNING]          ← GIL se pasa entre threads      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Impacto

```python
import time
from threading import Thread


def cpu_bound():
    """No se beneficia de threading."""
    count = 0
    for i in range(10_000_000):
        count += 1


def io_bound():
    """Sí se beneficia de threading."""
    time.sleep(1)  # GIL se libera durante I/O


# CPU-bound: threads NO ayudan
# I/O-bound: threads SÍ ayudan
```

---

## Soluciones

| Escenario | Solución |
|-----------|----------|
| CPU-bound | `multiprocessing` |
| I/O-bound | `threading` o `asyncio` |
| Mixto | Combinar ambos |
| High perf | Cython, Numba, C extensions |

---

## Free-threading (Python 3.13+)

```bash
# Python 3.13+ con GIL desactivado
python3.13t script.py  # -t flag para free-threaded
```

---

## Conceptos Relacionados

- [[Threading]] - Uso de threads
- [[Multiprocessing]] - Bypass del GIL
- [[AsyncIO Deep Dive]] - Alternativa async
- [[Software Engineering]] - Índice

---

*"The GIL: Python's simplicity trade-off."*
