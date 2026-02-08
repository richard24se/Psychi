# Python Guru Concept #5: Metaclasses (Classes are Objects Too)

Metaclasses are the "magic" behind class creation. They're what makes Python's object system so flexible. Understanding metaclasses means understanding that classes themselves are objects, created by other classes.

## The Type Hierarchy

```python
# Everything is an object
isinstance(5, object)        # True
isinstance(int, object)      # True
isinstance(type, object)     # True

# But what creates objects?
type(5)                      # <class 'int'>
type(int)                    # <class 'type'>
type(type)                   # <class 'type'> - type creates itself!

# Classes are instances of 'type'
class MyClass:
    pass

type(MyClass)                # <class 'type'>
isinstance(MyClass, type)    # True
```

## type: The Default Metaclass

You can create classes dynamically with `type()`:

```python
# Normal class definition
class Dog:
    def bark(self):
        return "Woof!"

# Equivalent using type()
Dog = type('Dog',              # name
           (),                 # bases (parent classes)
           {'bark': lambda self: "Woof!"})  # attributes dict

dog = Dog()
dog.bark()  # "Woof!"
```

## Creating a Custom Metaclass

```python
class Meta(type):
    def __new__(mcs, name, bases, namespace):
        print(f"Creating class {name}")
        # Modify the class before it's created
        namespace['created_by'] = 'Meta'
        return super().__new__(mcs, name, bases, namespace)
    
    def __init__(cls, name, bases, namespace):
        print(f"Initializing class {name}")
        super().__init__(name, bases, namespace)
    
    def __call__(cls, *args, **kwargs):
        print(f"Creating instance of {cls.__name__}")
        return super().__call__(*args, **kwargs)

class MyClass(metaclass=Meta):
    pass

# Output: Creating class MyClass
#         Initializing class MyClass

obj = MyClass()
# Output: Creating instance of MyClass

print(MyClass.created_by)  # "Meta"
```

## The Class Creation Process

When Python encounters a class definition:

1. **`__prepare__`**: Creates the namespace dictionary (rarely used)
2. **Class body executes**: Populates the namespace
3. **`__new__`**: Creates the class object
4. **`__init__`**: Initializes the class object
5. **`__call__`**: Called when creating instances

```python
class OrderedMeta(type):
    @classmethod
    def __prepare__(mcs, name, bases, **kwargs):
        print("Preparing namespace")
        return {}  # Could return OrderedDict to preserve order
    
    def __new__(mcs, name, bases, namespace):
        print(f"__new__: Creating {name}")
        return super().__new__(mcs, name, bases, namespace)
    
    def __init__(cls, name, bases, namespace):
        print(f"__init__: Initializing {name}")
        super().__init__(name, bases, namespace)

class Example(metaclass=OrderedMeta):
    x = 1
    y = 2
```

## Practical Use Case: Automatic Registration

```python
class PluginMeta(type):
    plugins = {}
    
    def __new__(mcs, name, bases, namespace):
        cls = super().__new__(mcs, name, bases, namespace)
        # Auto-register all plugins
        if name != 'Plugin':  # Skip base class
            mcs.plugins[name] = cls
        return cls

class Plugin(metaclass=PluginMeta):
    pass

class JSONPlugin(Plugin):
    format = "json"

class XMLPlugin(Plugin):
    format = "xml"

print(PluginMeta.plugins)
# {'JSONPlugin': <class 'JSONPlugin'>, 'XMLPlugin': <class 'XMLPlugin'>}
```

## Enforcing Class Constraints

```python
class AbstractMeta(type):
    def __new__(mcs, name, bases, namespace):
        # Enforce that subclasses implement required methods
        if bases:  # Not the base class itself
            required = getattr(bases[0], '_required_methods', [])
            for method in required:
                if method not in namespace:
                    raise TypeError(
                        f"{name} must implement {method}()"
                    )
        return super().__new__(mcs, name, bases, namespace)

class Interface(metaclass=AbstractMeta):
    _required_methods = ['process']

class GoodImplementation(Interface):
    def process(self):
        return "implemented"

class BadImplementation(Interface):  # TypeError!
    pass
```

## Singleton Pattern with Metaclass

```python
class Singleton(type):
    _instances = {}
    
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Database(metaclass=Singleton):
    def __init__(self):
        print("Connecting to database")

db1 = Database()  # Connecting to database
db2 = Database()  # (no output)
print(db1 is db2)  # True
```

## Metaclass Resolution Order (MRO)

```python
class Meta1(type):
    pass

class Meta2(type):
    pass

class Base1(metaclass=Meta1):
    pass

class Base2(metaclass=Meta2):
    pass

# This will fail - conflicting metaclasses
# class Derived(Base1, Base2):
#     pass

# Solution: Create a metaclass that inherits from both
class CombinedMeta(Meta1, Meta2):
    pass

class Derived(Base1, Base2, metaclass=CombinedMeta):
    pass
```

## When NOT to Use Metaclasses

> "Metaclasses are deeper magic than 99% of users should ever worry about. If you wonder whether you need them, you don't." - Tim Peters

Alternatives to consider first:
- **Decorators**: For modifying individual classes
- **`__init_subclass__`**: Python 3.6+ hook for subclass customization
- **Class decorators**: Simpler than metaclasses for many use cases

```python
# Modern alternative: __init_subclass__
class Plugin:
    plugins = {}
    
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        cls.plugins[cls.__name__] = cls

class JSONPlugin(Plugin):
    pass

print(Plugin.plugins)  # {'JSONPlugin': <class 'JSONPlugin'>}
```

## Why This Matters

Metaclasses power:
- ORMs (Django models, SQLAlchemy)
- ABCs (Abstract Base Classes)
- Enum types
- Framework magic (Flask, pytest)
- Plugin systems
- Domain-specific languages (DSLs)

Ready for #6?
