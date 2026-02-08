# Python Guru Concept #2: Mutable vs Immutable Objects (and the Consequences)

Understanding mutability is critical for avoiding subtle bugs and writing efficient Python code. This concept affects everything from function defaults to memory management.

## The Core Distinction

**Immutable objects**: Once created, cannot be changed. Creating a "new" value actually creates a new object.

- `int`, `float`, `bool`, `str`, `tuple`, `frozenset`, `bytes`

**Mutable objects**: Can be modified in-place without creating a new object.

- `list`, `dict`, `set`, `bytearray`, user-defined classes (by default)

## The Classic Gotcha: Mutable Default Arguments

```python
# WRONG - The list is created once at function definition
def add_item(item, items=[]):
    items.append(item)
    return items

add_item(1)  # [1]
add_item(2)  # [1, 2] - Surprise! Same list!

# RIGHT - Use None as sentinel
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

## Assignment vs Modification

```python
# Immutable - assignment creates new object
x = "hello"
y = x
x = x + " world"  # New string created
print(y)  # "hello" - y unchanged

# Mutable - modification affects all references
x = [1, 2, 3]
y = x
x.append(4)  # Modifies in place
print(y)  # [1, 2, 3, 4] - y sees the change!
```

## Identity vs Equality

```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

a == b  # True (equal values)
a is b  # False (different objects)
a is c  # True (same object)

# Immutable objects may be cached
x = 256
y = 256
x is y  # True (CPython caches small integers)

x = 257
y = 257
x is y  # False in interactive mode (not cached)
```

## Practical Implications

```python
# Safe copying
shallow = original.copy()  # or list(original)
deep = copy.deepcopy(original)  # for nested structures

# Tuple immutability is shallow
t = ([1, 2], 3)
t[0].append(3)  # Works! The list inside is mutable
t = (4, 5)      # Error! Can't reassign tuple elements
```

Understanding mutability helps you predict behavior, avoid bugs with shared references, and write more efficient code by choosing the right data structure.

Ready for #3?