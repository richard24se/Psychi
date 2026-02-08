# Python Guru Concept #4: Descriptors (The Magic Behind Properties and Methods)

Descriptors are one of Python's most powerful and least understood features. They're the mechanism behind properties, methods, static methods, class methods, and more. Understanding descriptors reveals how Python's object system really works.

## What is a Descriptor?

A descriptor is any object that implements one or more of these methods:
- `__get__(self, obj, type=None)` - getter
- `__set__(self, obj, value)` - setter  
- `__delete__(self, obj)` - deleter

When you access an attribute, Python's descriptor protocol determines what actually happens.

## The Descriptor Protocol in Action

```python
class Descriptor:
    def __get__(self, obj, objtype=None):
        print(f"Getting attribute from {obj}")
        return self.value
    
    def __set__(self, obj, value):
        print(f"Setting attribute on {obj} to {value}")
        self.value = value

class MyClass:
    attr = Descriptor()  # Descriptor assigned to class

obj = MyClass()
obj.attr = 10  # Calls Descriptor.__set__(descriptor, obj, 10)
print(obj.attr)  # Calls Descriptor.__get__(descriptor, obj, MyClass)
```

## How Methods Actually Work

Functions are descriptors! This is how methods get `self`:

```python
class MyClass:
    def method(self):
        return "called"

obj = MyClass()

# These are equivalent:
obj.method()
MyClass.method(obj)

# What really happens:
MyClass.__dict__['method'].__get__(obj, MyClass)()
```

The function's `__get__` method returns a **bound method** that automatically supplies `self`.

## Property: A Built-in Descriptor

```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius
    
    @property
    def fahrenheit(self):
        return self._celsius * 9/5 + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        self._celsius = (value - 32) * 5/9

# Property is just a descriptor that calls your functions
```

## Data vs Non-Data Descriptors

**Data descriptors**: Define both `__get__` and `__set__` (or `__delete__`)
- Higher priority than instance `__dict__`

**Non-data descriptors**: Define only `__get__`
- Lower priority than instance `__dict__`

```python
class DataDescriptor:
    def __get__(self, obj, type=None):
        return "data descriptor"
    def __set__(self, obj, value):
        pass

class NonDataDescriptor:
    def __get__(self, obj, type=None):
        return "non-data descriptor"

class Demo:
    dd = DataDescriptor()
    ndd = NonDataDescriptor()

obj = Demo()
obj.__dict__['ndd'] = "instance value"  # This wins!
obj.__dict__['dd'] = "instance value"   # Descriptor wins!

print(obj.ndd)  # "instance value"
print(obj.dd)   # "data descriptor"
```

## Practical Use Case: Type Validation

```python
class TypedProperty:
    def __init__(self, name, expected_type):
        self.name = name
        self.expected_type = expected_type
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        if not isinstance(value, self.expected_type):
            raise TypeError(f"{self.name} must be {self.expected_type}")
        obj.__dict__[self.name] = value

class Person:
    name = TypedProperty("name", str)
    age = TypedProperty("age", int)
    
    def __init__(self, name, age):
        self.name = name
        self.age = age

person = Person("Alice", 30)
person.age = "thirty"  # TypeError!
```

## Static Methods and Class Methods

These are descriptors too:

```python
class Method:
    @staticmethod
    def static():
        return "no self or cls"
    
    @classmethod
    def classy(cls):
        return f"called on {cls}"

# staticmethod's __get__ returns the raw function
# classmethod's __get__ returns a bound method with cls
```

## The Lookup Chain

When you access `obj.attr`, Python:
1. Checks if `attr` is a data descriptor in the class hierarchy
2. Checks `obj.__dict__`
3. Checks if `attr` is a non-data descriptor in the class hierarchy
4. Checks class `__dict__` and parent classes
5. Raises `AttributeError`

## Why This Matters

Descriptors explain:
- How `@property` works
- Why methods get `self` automatically
- How ORMs (like Django) create database fields
- How to create reusable validation logic
- The difference between `obj.method` and `Class.method`

Ready for #5?
