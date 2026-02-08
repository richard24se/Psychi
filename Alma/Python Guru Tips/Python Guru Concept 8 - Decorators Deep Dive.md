# Python Guru Concept #8: Decorators Deep Dive

Decorators are syntactic sugar for higher-order functions that modify or enhance other functions and classes. Mastering decorators unlocks powerful metaprogramming patterns.

## Decorator Fundamentals

```python
# A decorator is just a function that takes a function
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print("Before")
        result = func(*args, **kwargs)
        print("After")
        return result
    return wrapper

@my_decorator
def greet(name):
    print(f"Hello, {name}")

# Equivalent to: greet = my_decorator(greet)
```

## Preserving Function Metadata

```python
from functools import wraps

def my_decorator(func):
    @wraps(func)  # Preserves __name__, __doc__, etc.
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper

@my_decorator
def documented_func():
    """This docstring is preserved."""
    pass

print(documented_func.__name__)  # "documented_func", not "wrapper"
print(documented_func.__doc__)   # "This docstring is preserved."
```

## Decorators with Arguments

```python
def repeat(times):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(times=3)
def say_hello():
    print("Hello!")

# Equivalent to: say_hello = repeat(times=3)(say_hello)
```

## Class-Based Decorators

```python
class CountCalls:
    def __init__(self, func):
        self.func = func
        self.count = 0
    
    def __call__(self, *args, **kwargs):
        self.count += 1
        print(f"Call #{self.count}")
        return self.func(*args, **kwargs)

@CountCalls
def process():
    pass

process()  # Call #1
process()  # Call #2
print(process.count)  # 2
```

## Decorators That Work With or Without Arguments

```python
def smart_decorator(_func=None, *, option="default"):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            print(f"Option: {option}")
            return func(*args, **kwargs)
        return wrapper
    
    if _func is not None:
        return decorator(_func)
    return decorator

@smart_decorator  # Without arguments
def func1(): pass

@smart_decorator(option="custom")  # With arguments
def func2(): pass
```

## Stacking Decorators

```python
def bold(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        return f"<b>{func(*args, **kwargs)}</b>"
    return wrapper

def italic(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        return f"<i>{func(*args, **kwargs)}</i>"
    return wrapper

@bold
@italic
def text():
    return "Hello"

# Equivalent to: text = bold(italic(text))
text()  # "<b><i>Hello</i></b>"
```

## Method Decorators

```python
from functools import wraps

def validate_positive(func):
    @wraps(func)
    def wrapper(self, value):
        if value < 0:
            raise ValueError("Must be positive")
        return func(self, value)
    return wrapper

class Account:
    def __init__(self):
        self.balance = 0
    
    @validate_positive
    def deposit(self, amount):
        self.balance += amount
```

## Class Decorators

```python
def singleton(cls):
    instances = {}
    @wraps(cls)
    def get_instance(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    return get_instance

@singleton
class Database:
    pass

db1 = Database()
db2 = Database()
print(db1 is db2)  # True
```

## Practical Patterns

```python
# Memoization/Caching
from functools import lru_cache

@lru_cache(maxsize=128)
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

# Retry decorator
def retry(max_attempts=3, delay=1):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            import time
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise
                    time.sleep(delay)
        return wrapper
    return decorator

# Type checking
def enforce_types(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        hints = func.__annotations__
        # Validate types against hints
        return func(*args, **kwargs)
    return wrapper
```

## Why This Matters

Decorators enable:
- Aspect-oriented programming
- Cross-cutting concerns (logging, auth, caching)
- Clean separation of concerns
- Framework design patterns
- Metaprogramming

Ready for #9?
