# Python Guru Concept #6: Generators and Iterators (The Iteration Protocol)

Generators are one of Python's most elegant features for handling sequences lazily. Understanding the iteration protocol reveals how `for` loops really work.

## The Iterator Protocol

Any object implementing these methods is an iterator:
- `__iter__()` - Returns the iterator object itself
- `__next__()` - Returns the next value or raises `StopIteration`

```python
class Counter:
    def __init__(self, max_val):
        self.max_val = max_val
        self.current = 0
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.current >= self.max_val:
            raise StopIteration
        self.current += 1
        return self.current

for num in Counter(3):
    print(num)  # 1, 2, 3
```

## How `for` Loops Really Work

```python
# This:
for item in iterable:
    process(item)

# Is equivalent to:
iterator = iter(iterable)  # Calls __iter__
while True:
    try:
        item = next(iterator)  # Calls __next__
        process(item)
    except StopIteration:
        break
```

## Generator Functions: Lazy Iterators

```python
def countdown(n):
    while n > 0:
        yield n  # Pauses here, returns value
        n -= 1

gen = countdown(3)
next(gen)  # 3
next(gen)  # 2
next(gen)  # 1
next(gen)  # StopIteration
```

## Generator State Preservation

```python
def stateful_generator():
    print("Starting")
    x = yield 1
    print(f"Received: {x}")
    y = yield 2
    print(f"Received: {y}")
    yield 3

gen = stateful_generator()
print(next(gen))        # Starting, then 1
print(gen.send(10))     # Received: 10, then 2
print(gen.send(20))     # Received: 20, then 3
```

## Generator Expressions

```python
# List comprehension - creates full list in memory
squares_list = [x**2 for x in range(1000000)]

# Generator expression - lazy evaluation
squares_gen = (x**2 for x in range(1000000))

# Memory efficient!
sum(x**2 for x in range(1000000))
```

## `yield from`: Delegating to Sub-generators

```python
def chain(*iterables):
    for iterable in iterables:
        yield from iterable

list(chain([1, 2], [3, 4], [5]))  # [1, 2, 3, 4, 5]

# Equivalent to:
def chain_verbose(*iterables):
    for iterable in iterables:
        for item in iterable:
            yield item
```

## Infinite Generators

```python
def infinite_sequence():
    num = 0
    while True:
        yield num
        num += 1

# Use with islice to limit
from itertools import islice
list(islice(infinite_sequence(), 5))  # [0, 1, 2, 3, 4]
```

## Generator Pipeline Pattern

```python
def read_lines(filename):
    with open(filename) as f:
        for line in f:
            yield line.strip()

def filter_comments(lines):
    for line in lines:
        if not line.startswith('#'):
            yield line

def parse_json(lines):
    import json
    for line in lines:
        yield json.loads(line)

# Memory efficient pipeline
pipeline = parse_json(filter_comments(read_lines('data.jsonl')))
for record in pipeline:
    process(record)
```

## Generator Methods

```python
def managed_generator():
    try:
        while True:
            value = yield
            print(f"Got: {value}")
    except GeneratorExit:
        print("Generator closed")
    finally:
        print("Cleanup")

gen = managed_generator()
next(gen)          # Prime the generator
gen.send("hello")  # Got: hello
gen.throw(ValueError, "error")  # Raises inside generator
gen.close()        # Triggers GeneratorExit
```

## Why This Matters

Generators enable:
- Memory-efficient data processing
- Lazy evaluation
- Coroutine-based concurrency (async/await foundation)
- Pipeline architectures
- Infinite sequences

Ready for #7?
