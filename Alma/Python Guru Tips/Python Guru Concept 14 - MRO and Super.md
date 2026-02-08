# Python Guru Concept #14: Method Resolution Order (MRO) and `super()`

Understanding how Python resolves methods in inheritance hierarchies is essential for designing clean class hierarchies and avoiding the "diamond problem."

## The Diamond Problem

```python
class A:
    def method(self):
        print("A")

class B(A):
    def method(self):
        print("B")
        super().method()

class C(A):
    def method(self):
        print("C")
        super().method()

class D(B, C):
    def method(self):
        print("D")
        super().method()

d = D()
d.method()
# D -> B -> C -> A (not D -> B -> A -> C -> A!)
```

## The C3 Linearization Algorithm

```python
# Python uses C3 linearization to compute MRO
# Guarantees:
# 1. Children before parents
# 2. Order of bases is preserved
# 3. Consistent across the hierarchy

class D(B, C):
    pass

print(D.__mro__)
# (<class 'D'>, <class 'B'>, <class 'C'>, <class 'A'>, <class 'object'>)

# Or use mro() method
print(D.mro())
```

## How `super()` Really Works

```python
# super() is not "call my parent"
# It's "call the next class in MRO"

class A:
    def __init__(self):
        print("A.__init__")
        super().__init__()

class B(A):
    def __init__(self):
        print("B.__init__")
        super().__init__()

class C(A):
    def __init__(self):
        print("C.__init__")
        super().__init__()

class D(B, C):
    def __init__(self):
        print("D.__init__")
        super().__init__()

D()
# D.__init__
# B.__init__
# C.__init__
# A.__init__
```

## Cooperative Multiple Inheritance

```python
# All classes must use super() for this to work

class LoggingMixin:
    def __init__(self, *args, **kwargs):
        print(f"LoggingMixin init: {args}")
        super().__init__(*args, **kwargs)

class Serializable:
    def __init__(self, *args, **kwargs):
        print(f"Serializable init: {args}")
        super().__init__(*args, **kwargs)

class User(LoggingMixin, Serializable):
    def __init__(self, name, **kwargs):
        print(f"User init: {name}")
        super().__init__(name, **kwargs)
        self.name = name

u = User("Alice")
# User init: Alice
# LoggingMixin init: ('Alice',)
# Serializable init: ('Alice',)
```

## The Two-Argument Form of `super()`

```python
class Parent:
    def greet(self):
        return "Parent"

class Child(Parent):
    def greet(self):
        # These are equivalent:
        return super().greet()              # Python 3+
        return super(Child, self).greet()   # Explicit
        return super(__class__, self).greet()  # Using __class__

# Useful for accessing specific parent
class GrandChild(Child):
    def greet(self):
        # Skip Child, call Parent directly (not recommended)
        return super(Child, self).greet()
```

## Breaking the MRO

```python
# Some inheritance patterns are impossible

class A(X, Y): pass
class B(Y, X): pass

# This will raise TypeError!
# class C(A, B): pass
# MRO conflict: X before Y (from A) vs Y before X (from B)
```

## `super()` with Class Methods

```python
class Base:
    @classmethod
    def create(cls):
        return cls()

class Derived(Base):
    @classmethod
    def create(cls):
        # super() works with classmethods too
        instance = super().create()
        instance.derived_attr = True
        return instance
```

## Inspecting the MRO

```python
class Demo(SomeClass, AnotherClass):
    pass

# View the MRO
print(Demo.__mro__)
print(Demo.mro())

# Check if method is overridden
def is_overridden(cls, method_name):
    method = getattr(cls, method_name)
    for parent in cls.__mro__[1:]:
        if hasattr(parent, method_name):
            return getattr(parent, method_name) is not method
    return False
```

## Practical Guidelines

```python
# 1. Always use super() in __init__
class MyClass(Parent):
    def __init__(self, my_arg, **kwargs):
        super().__init__(**kwargs)  # Pass unknown args up
        self.my_arg = my_arg

# 2. Accept and pass **kwargs for mixin compatibility
class Mixin:
    def __init__(self, **kwargs):
        super().__init__(**kwargs)

# 3. Document your MRO expectations
class Plugin(Mixin, Base):
    """Requires Mixin to come before Base in inheritance."""
    pass
```

## Why This Matters

Understanding MRO helps you:
- Design clean multiple inheritance
- Create effective mixins
- Debug inheritance issues
- Understand framework magic
- Write cooperative base classes

Ready for #15?
