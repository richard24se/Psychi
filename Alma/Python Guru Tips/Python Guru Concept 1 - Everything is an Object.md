
# Python Guru Concept #1: Everything is an Object (and Objects are First-Class)
One of the most fundamental concepts that separates Python novices from experts is truly understanding that **everything in Python is an object**, and objects are first-class citizens.

## What This Really Means

In Python, literally everything—integers, strings, functions, classes, modules, even code itself—is an object. They all:

- Have an identity (id)
- Have a type
- Can be assigned to variables
- Can be passed as arguments
- Can be returned from functions
- Can be stored in data structures

## The Power of First-Class Functions

```python
# Functions are objects - you can treat them like any other value
def greet(name):
    return f"Hello, {name}!"

# Assign to variable
say_hello = greet

# Store in data structure
operations = [greet, str.upper, len]

# Pass as argument
def apply_twice(func, arg):
    return func(func(arg))

# Return from function
def get_operation(op_type):
    return greet if op_type == "friendly" else str.upper
```

## Everything Has a Type

```python
type(5)           # <class 'int'>
type(greet)       # <class 'function'>
type(int)         # <class 'type'>
type(type)        # <class 'type'> - types are objects too!
```

## Practical Implications

This concept enables powerful patterns like decorators, higher-order functions, metaclasses, and dynamic code generation. Understanding this deeply changes how you architect Python programs.

Review next one [[Python Guru Concept 2 - Mutable vs Immutable Objects]] 
