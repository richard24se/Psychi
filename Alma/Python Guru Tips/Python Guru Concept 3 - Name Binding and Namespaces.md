# Python Guru Concept #3: Name Binding and Namespaces (The LEGB Rule)

Understanding how Python resolves names is essential for mastering scope, closures, and avoiding confusing bugs. Python doesn't have "variables" in the traditional sense—it has **names bound to objects**.

## Name Binding vs Assignment

```python
# This doesn't create a "variable box" that holds 42
# It creates an int object (42) and binds the name 'x' to it
x = 42

# Rebinding - x now points to a different object
x = "hello"
```

## The LEGB Rule: Name Resolution Order

Python searches for names in this order:
1. **L**ocal - Inside the current function
2. **E**nclosing - In enclosing functions (for nested functions)
3. **G**lobal - At the module level
4. **B**uilt-in - Python's built-in namespace

```python
x = "global"

def outer():
    x = "enclosing"
    
    def inner():
        x = "local"
        print(x)  # local
    
    inner()
    print(x)  # enclosing

outer()
print(x)  # global
```

## The `global` and `nonlocal` Keywords

```python
counter = 0

def increment():
    global counter  # Without this, creates local 'counter'
    counter += 1

# For nested scopes
def outer():
    count = 0
    
    def inner():
        nonlocal count  # Modifies enclosing scope's count
        count += 1
        return count
    
    return inner

counter = outer()
counter()  # 1
counter()  # 2
```

## The Assignment Trap

```python
x = 10

def confusing():
    print(x)  # You might expect 10...
    x = 5     # But this makes x local for ENTIRE function!
    
confusing()  # UnboundLocalError!

# Python sees assignment and treats x as local everywhere in the function
```

## Closures: Capturing Enclosing Scope

```python
def make_multiplier(n):
    def multiply(x):
        return x * n  # 'n' is captured from enclosing scope
    return multiply

times_3 = make_multiplier(3)
times_5 = make_multiplier(5)

times_3(10)  # 30
times_5(10)  # 50

# Each closure maintains its own captured 'n'
```

## Late Binding Gotcha (Classic Loop Problem)

```python
# WRONG - All functions share the same 'i'
funcs = []
for i in range(3):
    funcs.append(lambda: i)

[f() for f in funcs]  # [2, 2, 2] - All see final value!

# RIGHT - Capture current value as default argument
funcs = []
for i in range(3):
    funcs.append(lambda i=i: i)

[f() for f in funcs]  # [0, 1, 2]
```

## Practical Namespace Inspection

```python
# See all names in current scope
locals()   # Local namespace (dict)
globals()  # Global namespace (dict)
dir()      # Names in current scope

# See what an object contains
dir(object)
vars(object)  # Object's __dict__
```

## Why This Matters

Understanding name binding explains:
- Why function arguments create local names
- How decorators work
- Why closures are powerful
- How `import` really works (creates name bindings)
- Why you can't modify outer variables without `global`/`nonlocal`

Ready for #4?
