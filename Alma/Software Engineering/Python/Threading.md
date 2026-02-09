# Threading 🧵

> Concurrencia para I/O-bound tasks.

---

## ThreadPoolExecutor

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import requests
import logging

logger = logging.getLogger(__name__)


def fetch_url(url: str) -> dict:
    response = requests.get(url)
    return {"url": url, "status": response.status_code}


urls = ["https://api1.com", "https://api2.com", "https://api3.com"]

with ThreadPoolExecutor(max_workers=10) as executor:
    futures = {executor.submit(fetch_url, url): url for url in urls}
    
    for future in as_completed(futures):
        result = future.result()
        logger.info(f"Fetched: {result}")
```

---

## Thread Class

```python
from threading import Thread, Lock, Event


class Worker(Thread):
    def __init__(self, name: str, data: list):
        super().__init__()
        self.name = name
        self.data = data
    
    def run(self):
        for item in self.data:
            process(item)


worker = Worker("worker-1", data)
worker.start()
worker.join()
```

---

## Lock para Thread Safety

```python
counter = 0
lock = Lock()


def increment():
    global counter
    with lock:
        counter += 1


# Múltiples threads pueden llamar increment() de forma segura
```

---

## Conceptos Relacionados

- [[Multiprocessing]] - CPU-bound
- [[AsyncIO Deep Dive]] - Async I/O
- [[Python GIL Explained]] - Global Interpreter Lock
- [[Software Engineering]] - Índice

---

*"Threads for I/O, processes for CPU."*
