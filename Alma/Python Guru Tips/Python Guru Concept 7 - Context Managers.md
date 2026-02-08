# Python Guru Concept #7: Context Managers (The `with` Statement Protocol)

Context managers ensure resources are properly acquired and released, even when exceptions occur. They're essential for writing robust, leak-free code.

## The Context Manager Protocol

Any object implementing these methods works with `with`:
- `__enter__(self)` - Set up and return resource
- `__exit__(self, exc_type, exc_val, exc_tb)` - Cleanup

```python
class FileManager:
    def __init__(self, filename, mode):
        self.filename = filename
        self.mode = mode
        self.file = None
    
    def __enter__(self):
        self.file = open(self.filename, self.mode)
        return self.file
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.file:
            self.file.close()
        return False  # Don't suppress exceptions

with FileManager('test.txt', 'w') as f:
    f.write('Hello')
# File is automatically closed
```

## Exception Handling in `__exit__`

```python
class SuppressErrors:
    def __init__(self, *exceptions):
        self.exceptions = exceptions
    
    def __enter__(self):
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is not None:
            if issubclass(exc_type, self.exceptions):
                print(f"Suppressed: {exc_val}")
                return True  # Suppress the exception
        return False

with SuppressErrors(ValueError, TypeError):
    int("not a number")  # Suppressed!
print("Continues normally")
```

## The `contextlib` Module

```python
from contextlib import contextmanager

@contextmanager
def timer():
    import time
    start = time.time()
    try:
        yield  # Code in 'with' block runs here
    finally:
        elapsed = time.time() - start
        print(f"Elapsed: {elapsed:.2f}s")

with timer():
    sum(range(1000000))
```

## Reusable Context Managers

```python
from contextlib import contextmanager

@contextmanager
def temporary_attribute(obj, name, value):
    original = getattr(obj, name, None)
    setattr(obj, name, value)
    try:
        yield
    finally:
        if original is None:
            delattr(obj, name)
        else:
            setattr(obj, name, original)

class Config:
    debug = False

with temporary_attribute(Config, 'debug', True):
    print(Config.debug)  # True
print(Config.debug)  # False
```

## Nested Context Managers

```python
# Multiple contexts
with open('in.txt') as src, open('out.txt', 'w') as dst:
    dst.write(src.read())

# Using ExitStack for dynamic contexts
from contextlib import ExitStack

with ExitStack() as stack:
    files = [stack.enter_context(open(f)) for f in filenames]
    # All files will be closed when exiting
```

## Async Context Managers

```python
class AsyncResource:
    async def __aenter__(self):
        await self.connect()
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.disconnect()
        return False

# Usage
async with AsyncResource() as resource:
    await resource.do_something()
```

## Practical Patterns

```python
# Database transaction
@contextmanager
def transaction(connection):
    try:
        yield connection.cursor()
        connection.commit()
    except Exception:
        connection.rollback()
        raise

# Lock management
@contextmanager
def acquire_lock(lock, timeout=None):
    acquired = lock.acquire(timeout=timeout)
    if not acquired:
        raise TimeoutError("Could not acquire lock")
    try:
        yield
    finally:
        lock.release()

# Redirect stdout
from contextlib import redirect_stdout
import io

buffer = io.StringIO()
with redirect_stdout(buffer):
    print("Captured!")
output = buffer.getvalue()
```

## Why This Matters

Context managers ensure:
- Resources are always released
- Clean setup/teardown patterns
- Exception-safe code
- Readable resource management
- Database transaction handling

Ready for #8?
