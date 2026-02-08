# Python Guru Concept #13: Coroutines and Async/Await

Async programming enables efficient I/O-bound concurrency on a single thread. Understanding how coroutines work under the hood demystifies async Python.

## Coroutines are Not Threads

```python
import asyncio

async def fetch_data():
    print("Fetching...")
    await asyncio.sleep(1)  # Non-blocking wait
    print("Done!")
    return {"data": 42}

# Calling a coroutine returns a coroutine object
coro = fetch_data()  # Nothing happens yet!
print(type(coro))    # <class 'coroutine'>

# Must be awaited or run
result = asyncio.run(fetch_data())
```

## The Event Loop

```python
import asyncio

async def main():
    # The event loop manages coroutine execution
    loop = asyncio.get_running_loop()
    print(f"Event loop: {loop}")
    
    # Schedule multiple coroutines
    await asyncio.gather(
        task1(),
        task2(),
        task3(),
    )

# Event loop lifecycle
loop = asyncio.new_event_loop()
loop.run_until_complete(main())
loop.close()

# Or simply (Python 3.7+)
asyncio.run(main())
```

## How `await` Works

```python
# await suspends the coroutine and yields control
async def example():
    print("Before await")
    await asyncio.sleep(1)  # Suspends here
    print("After await")    # Resumes here

# What you can await:
# - Coroutines (async def)
# - Tasks (asyncio.create_task())
# - Futures (low-level)
# - Objects with __await__ method
```

## Creating Awaitable Objects

```python
class AsyncFetcher:
    def __init__(self, data):
        self.data = data
    
    def __await__(self):
        # Must return an iterator
        yield from asyncio.sleep(1).__await__()
        return self.data

async def main():
    result = await AsyncFetcher({"key": "value"})
    print(result)
```

## Tasks: Concurrent Execution

```python
async def fetch_url(url):
    await asyncio.sleep(1)  # Simulate I/O
    return f"Data from {url}"

async def main():
    # Sequential - takes 3 seconds
    r1 = await fetch_url("url1")
    r2 = await fetch_url("url2")
    r3 = await fetch_url("url3")
    
    # Concurrent - takes ~1 second
    tasks = [
        asyncio.create_task(fetch_url("url1")),
        asyncio.create_task(fetch_url("url2")),
        asyncio.create_task(fetch_url("url3")),
    ]
    results = await asyncio.gather(*tasks)
```

## Async Context Managers

```python
class AsyncConnection:
    async def connect(self):
        await asyncio.sleep(0.1)
        print("Connected")
    
    async def close(self):
        await asyncio.sleep(0.1)
        print("Closed")
    
    async def __aenter__(self):
        await self.connect()
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.close()

async def main():
    async with AsyncConnection() as conn:
        print("Using connection")
```

## Async Iterators

```python
class AsyncRange:
    def __init__(self, stop):
        self.stop = stop
    
    def __aiter__(self):
        self.current = 0
        return self
    
    async def __anext__(self):
        if self.current >= self.stop:
            raise StopAsyncIteration
        await asyncio.sleep(0.1)
        self.current += 1
        return self.current - 1

async def main():
    async for i in AsyncRange(5):
        print(i)
```

## Async Generators

```python
async def async_range(stop):
    for i in range(stop):
        await asyncio.sleep(0.1)
        yield i

async def main():
    async for i in async_range(5):
        print(i)
    
    # Async comprehension
    values = [i async for i in async_range(5)]
```

## Error Handling

```python
async def risky_operation():
    await asyncio.sleep(1)
    raise ValueError("Something went wrong")

async def main():
    task = asyncio.create_task(risky_operation())
    
    try:
        result = await task
    except ValueError as e:
        print(f"Caught: {e}")
    
    # Check if task had exception
    if task.done() and task.exception():
        print(task.exception())
```

## Common Patterns

```python
# Timeout
async def with_timeout():
    try:
        await asyncio.wait_for(slow_operation(), timeout=5.0)
    except asyncio.TimeoutError:
        print("Timed out!")

# Semaphore for rate limiting
async def rate_limited():
    semaphore = asyncio.Semaphore(10)  # Max 10 concurrent
    
    async def limited_fetch(url):
        async with semaphore:
            return await fetch(url)
    
    tasks = [limited_fetch(url) for url in urls]
    return await asyncio.gather(*tasks)

# Run blocking code in executor
async def with_blocking():
    loop = asyncio.get_running_loop()
    result = await loop.run_in_executor(None, blocking_function)
```

## Why This Matters

Async/await enables:
- Efficient I/O concurrency
- Thousands of simultaneous connections
- Web servers and API clients
- Real-time applications
- Database connection pools

Ready for #14?
