# Python Guru Concept #10: The Global Interpreter Lock (GIL)

The GIL is one of Python's most debated features. Understanding it is crucial for writing performant concurrent code and knowing when to use threads vs processes.

## What is the GIL?

The GIL is a mutex that protects access to Python objects, preventing multiple threads from executing Python bytecode simultaneously.

```python
# Even with multiple threads, only ONE executes Python code at a time
import threading

counter = 0

def increment():
    global counter
    for _ in range(1000000):
        counter += 1  # Not atomic!

threads = [threading.Thread(target=increment) for _ in range(2)]
for t in threads: t.start()
for t in threads: t.join()

print(counter)  # Less than 2000000 - race condition!
```

## Why Does Python Have a GIL?

1. **Simplifies memory management** - Reference counting is simpler
2. **C extension compatibility** - Many C extensions aren't thread-safe
3. **Single-threaded performance** - No locking overhead for single thread

## CPU-Bound vs I/O-Bound

```python
import threading
import time

# I/O-bound: GIL is released during I/O
def io_bound():
    time.sleep(1)  # GIL released!

# CPU-bound: GIL limits parallelism
def cpu_bound():
    sum(range(10000000))  # GIL held

# Threads help with I/O-bound
# Processes help with CPU-bound
```

## When the GIL is Released

```python
# GIL is released during:
# - I/O operations (file, network, sleep)
# - Many NumPy operations (C code)
# - Waiting for locks

import numpy as np

# NumPy releases GIL for many operations
arr = np.random.rand(10000, 10000)
result = np.matmul(arr, arr)  # Parallel in C!
```

## Multiprocessing: Bypassing the GIL

```python
from multiprocessing import Pool, cpu_count

def cpu_intensive(n):
    return sum(i * i for i in range(n))

# Each process has its own GIL
with Pool(cpu_count()) as pool:
    results = pool.map(cpu_intensive, [10000000] * 4)
```

## Concurrent.futures: Best of Both

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
import requests

urls = ['http://example.com'] * 10

# ThreadPoolExecutor for I/O-bound
with ThreadPoolExecutor(max_workers=10) as executor:
    responses = list(executor.map(requests.get, urls))

# ProcessPoolExecutor for CPU-bound
def compute(n):
    return sum(range(n))

with ProcessPoolExecutor() as executor:
    results = list(executor.map(compute, [10**7] * 4))
```

## Threading Still Useful

```python
import threading
import queue

# Producer-consumer pattern
q = queue.Queue()

def producer():
    for i in range(100):
        q.put(i)
    q.put(None)  # Sentinel

def consumer():
    while True:
        item = q.get()  # Blocks, releases GIL
        if item is None:
            break
        process(item)

# Threads are great for I/O multiplexing
```

## Async: Another Alternative

```python
import asyncio
import aiohttp

async def fetch(session, url):
    async with session.get(url) as response:
        return await response.text()

async def main():
    async with aiohttp.ClientSession() as session:
        tasks = [fetch(session, url) for url in urls]
        results = await asyncio.gather(*tasks)

# Single thread, no GIL concern
# But only for I/O-bound concurrency
```

## Free-Threading Python (3.13+)

```python
# Python 3.13 introduces experimental free-threading
# Run with: python -X gil=0

# When GIL is disabled:
# - True thread parallelism for CPU-bound
# - Need explicit synchronization
# - Some performance trade-offs

import threading
lock = threading.Lock()

counter = 0
def safe_increment():
    global counter
    with lock:
        counter += 1
```

## Why This Matters

Understanding the GIL helps you:
- Choose threads vs processes correctly
- Write performant concurrent code
- Debug performance issues
- Leverage C extensions effectively
- Prepare for Python's concurrent future

Ready for #11?
