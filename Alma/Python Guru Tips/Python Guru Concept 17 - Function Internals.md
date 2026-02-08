# Python Guru Concept #17: Function Internals (Closures, Cells, and Code Objects)

Understanding how functions work internally reveals the mechanics behind closures, decorators, and Python's execution model.

## Functions are Objects

```python
def greet(name):
    """Say hello."""
    return f"Hello, {name}"

# Functions have attributes
print(greet.__name__)        # 'greet'
print(greet.__doc__)         # 'Say hello.'
print(greet.__module__)      # '__main__'
print(greet.__defaults__)    # None (or tuple of defaults)
print(greet.__annotations__) # {} (type hints)
print(greet.__code__)        # <code object greet...>
```

## The Code Object

```python
def example(a, b, c=10):
    x = a + b
    y = x * c
    return y

code = example.__code__

# Local variables
print(code.co_varnames)   # ('a', 'b', 'c', 'x', 'y')

# Number of arguments
print(code.co_argcount)   # 3

# Bytecode
print(code.co_code)       # Compiled bytecode

# Constants in the function
print(code.co_consts)     # (None, 10)

# Disassemble to see bytecode
import dis
dis.dis(example)
```

## How Closures Work

```python
def outer(x):
    def inner(y):
        return x + y  # 'x' is a free variable
    return inner

add_5 = outer(5)
add_10 = outer(10)

print(add_5(3))   # 8
print(add_10(3))  # 13

# Closures capture variables in cells
print(add_5.__code__.co_freevars)  # ('x',)
print(add_5.__closure__)  # (<cell object>,)
print(add_5.__closure__[0].cell_contents)  # 5
```

## Cell Objects

```python
def make_counter():
    count = 0
    def increment():
        nonlocal count
        count += 1
        return count
    return increment

counter = make_counter()

# The cell object wraps the variable
cell = counter.__closure__[0]
print(cell.cell_contents)  # 0

counter()  # 1
print(cell.cell_contents)  # 1

counter()  # 2
print(cell.cell_contents)  # 2
```

## Creating Functions Dynamically

```python
# Using exec
code = """
def dynamic_add(a, b):
    return a + b
"""
exec(code)
print(dynamic_add(1, 2))  # 3

# Using types.FunctionType
import types

def template(x):
    return x * 2

# Create a new function from code object
new_func = types.FunctionType(
    template.__code__,
    globals(),
    "my_doubler"
)
print(new_func(5))  # 10
print(new_func.__name__)  # 'my_doubler'
```

## Modifying Functions at Runtime

```python
def original():
    return "original"

# Change the code object (dangerous!)
def replacement():
    return "replaced"

original.__code__ = replacement.__code__
print(original())  # "replaced"

# Add attributes
original.custom_attr = "metadata"
print(original.custom_attr)
```

## Default Argument Gotcha (Deep Dive)

```python
def append_to(item, lst=[]):
    lst.append(item)
    return lst

# Defaults are evaluated ONCE at definition
print(append_to.__defaults__)  # ([],)

print(append_to(1))  # [1]
print(append_to(2))  # [1, 2] - Same list!
print(append_to.__defaults__)  # ([1, 2],)

# The fix
def append_to_fixed(item, lst=None):
    if lst is None:
        lst = []
    lst.append(item)
    return lst
```

## Lambda Internals

```python
# Lambdas are just anonymous functions
square = lambda x: x ** 2

print(type(square))           # <class 'function'>
print(square.__name__)        # '<lambda>'
print(square.__code__.co_varnames)  # ('x',)

# Disassemble a lambda
import dis
dis.dis(lambda x: x + 1)
```

## Inspecting Functions

```python
import inspect

def complex_func(a, b, *args, key=None, **kwargs):
    """Docstring here."""
    local_var = a + b
    return local_var

# Get signature
sig = inspect.signature(complex_func)
print(sig)  # (a, b, *args, key=None, **kwargs)

# Get source code
print(inspect.getsource(complex_func))

# Get parameters
for name, param in sig.parameters.items():
    print(f"{name}: {param.kind.name}")
```

## Why This Matters

Understanding function internals helps you:
- Debug closure issues
- Write advanced decorators
- Create metaprogramming tools
- Understand Python's execution
- Build bytecode analyzers

Ready for #18?
