# Python Guru Concept #18: The Attribute Access Chain

Understanding how Python resolves attribute access is key to mastering descriptors, properties, and custom attribute handling.

## The Attribute Lookup Order

When you access `obj.attr`, Python follows this order:

1. **Data descriptors** from the class (and parents)
2. **Instance `__dict__`**
3. **Non-data descriptors** from the class
4. **Class `__dict__`** (and parent classes)
5. **`__getattr__`** (if defined)

```python
class DataDescriptor:
    def __get__(self, obj, type=None):
        return "data descriptor"
    def __set__(self, obj, value):
        pass

class NonDataDescriptor:
    def __get__(self, obj, type=None):
        return "non-data descriptor"

class MyClass:
    data_attr = DataDescriptor()
    nondata_attr = NonDataDescriptor()

obj = MyClass()
obj.__dict__['data_attr'] = "instance value"
obj.__dict__['nondata_attr'] = "instance value"

print(obj.data_attr)     # "data descriptor" (descriptor wins!)
print(obj.nondata_attr)  # "instance value" (instance wins!)
```

## `__getattribute__`: The Gatekeeper

```python
class Traced:
    def __init__(self, value):
        self.value = value
    
    def __getattribute__(self, name):
        print(f"Accessing: {name}")
        return super().__getattribute__(name)

obj = Traced(42)
print(obj.value)
# Accessing: value
# 42
```

## `__getattr__`: The Fallback

```python
class Flexible:
    def __init__(self):
        self.real = "exists"
    
    def __getattr__(self, name):
        # Only called when attribute NOT found
        return f"<missing: {name}>"

obj = Flexible()
print(obj.real)     # "exists"
print(obj.missing)  # "<missing: missing>"
```

## `__setattr__`: All Assignments

```python
class Validated:
    def __init__(self, value):
        self.value = value  # Triggers __setattr__
    
    def __setattr__(self, name, value):
        print(f"Setting {name} = {value}")
        if name == 'value' and value < 0:
            raise ValueError("Must be positive")
        super().__setattr__(name, value)

obj = Validated(10)  # Setting value = 10
obj.value = -5       # Raises ValueError
```

## `__delattr__`: Attribute Deletion

```python
class Protected:
    def __init__(self):
        self.can_delete = True
        self.protected = True
    
    def __delattr__(self, name):
        if name == 'protected':
            raise AttributeError("Cannot delete protected")
        super().__delattr__(name)

obj = Protected()
del obj.can_delete  # Works
del obj.protected   # Raises AttributeError
```

## `__slots__` and Attribute Access

```python
class Slotted:
    __slots__ = ['x', 'y']
    
    def __init__(self, x, y):
        self.x = x
        self.y = y

obj = Slotted(1, 2)

# No __dict__!
# obj.__dict__  # AttributeError

# Can't add new attributes
# obj.z = 3  # AttributeError

# Slots are implemented as descriptors
print(type(Slotted.x))  # <class 'member_descriptor'>
```

## Dynamic Attribute Classes

```python
class AttrDict:
    """Dictionary with attribute access."""
    
    def __init__(self, data=None):
        super().__setattr__('_data', data or {})
    
    def __getattr__(self, name):
        try:
            return self._data[name]
        except KeyError:
            raise AttributeError(name)
    
    def __setattr__(self, name, value):
        self._data[name] = value
    
    def __delattr__(self, name):
        del self._data[name]

d = AttrDict({'x': 1})
print(d.x)  # 1
d.y = 2
print(d.y)  # 2
```

## Property vs Descriptor vs `__getattr__`

```python
class Example:
    def __init__(self):
        self._value = 0
    
    # Property: best for simple computed attributes
    @property
    def prop(self):
        return self._value * 2
    
    # __getattr__: for dynamic/unknown attributes
    def __getattr__(self, name):
        if name.startswith('dynamic_'):
            return f"Generated: {name}"
        raise AttributeError(name)

# Descriptor: best for reusable attribute logic
class TypeChecked:
    def __init__(self, name, type_):
        self.name = name
        self.type_ = type_
    
    def __get__(self, obj, type=None):
        if obj is None:
            return self
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        if not isinstance(value, self.type_):
            raise TypeError(f"Expected {self.type_}")
        obj.__dict__[self.name] = value
```

## Why This Matters

Understanding attribute access helps you:
- Implement custom attribute behavior
- Debug attribute errors
- Create ORMs and proxy objects
- Optimize with `__slots__`
- Build lazy-loading patterns

Ready for #19?
