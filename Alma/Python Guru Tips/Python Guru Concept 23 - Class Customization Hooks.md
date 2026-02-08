# Python Guru Concept #23: `__init_subclass__` and Class Customization Hooks

Modern Python provides elegant hooks for customizing class creation without the complexity of metaclasses. These patterns are cleaner and more maintainable.

## `__init_subclass__`: The Modern Way

```python
class Plugin:
    plugins = {}
    
    def __init_subclass__(cls, *, plugin_name=None, **kwargs):
        super().__init_subclass__(**kwargs)
        name = plugin_name or cls.__name__.lower()
        cls.plugins[name] = cls

class JSONPlugin(Plugin, plugin_name="json"):
    def process(self):
        return "JSON processing"

class XMLPlugin(Plugin):  # Uses class name
    def process(self):
        return "XML processing"

print(Plugin.plugins)
# {'json': <class 'JSONPlugin'>, 'xmlplugin': <class 'XMLPlugin'>}
```

## Enforcing Subclass Contracts

```python
class Validated:
    required_methods = []
    
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        for method in cls.required_methods:
            if not callable(getattr(cls, method, None)):
                raise TypeError(
                    f"{cls.__name__} must implement {method}()"
                )

class Handler(Validated):
    required_methods = ['handle', 'validate']

class GoodHandler(Handler):
    def handle(self):
        pass
    def validate(self):
        pass

# This raises TypeError
# class BadHandler(Handler):
#     pass
```

## Automatic Registration Pattern

```python
class Serializer:
    _registry = {}
    
    def __init_subclass__(cls, *, format_type=None, **kwargs):
        super().__init_subclass__(**kwargs)
        if format_type:
            cls._registry[format_type] = cls
    
    @classmethod
    def get_serializer(cls, format_type):
        return cls._registry.get(format_type)

class JSONSerializer(Serializer, format_type="json"):
    def serialize(self, data):
        import json
        return json.dumps(data)

class YAMLSerializer(Serializer, format_type="yaml"):
    def serialize(self, data):
        import yaml
        return yaml.dump(data)

# Factory pattern
serializer = Serializer.get_serializer("json")()
```

## `__set_name__`: Descriptor Naming Hook

```python
class Attribute:
    def __set_name__(self, owner, name):
        # Called automatically when class is created
        self.name = name
        self.private_name = f'_{name}'
    
    def __get__(self, obj, type=None):
        if obj is None:
            return self
        return getattr(obj, self.private_name, None)
    
    def __set__(self, obj, value):
        setattr(obj, self.private_name, value)

class Person:
    name = Attribute()  # __set_name__ called with 'name'
    age = Attribute()   # __set_name__ called with 'age'

p = Person()
p.name = "Alice"
print(p._name)  # "Alice" - stored in _name
```

## `__class_getitem__`: Generic Class Syntax

```python
class MyContainer:
    def __init__(self, item_type):
        self.item_type = item_type
        self.items = []
    
    def __class_getitem__(cls, item_type):
        # Called for MyContainer[int]
        def factory():
            return cls(item_type)
        factory.__name__ = f'{cls.__name__}[{item_type.__name__}]'
        return factory

# Now supports generic syntax
IntContainer = MyContainer[int]
container = IntContainer()
print(container.item_type)  # <class 'int'>
```

## Combining Hooks

```python
class Model:
    """ORM-like base class using modern hooks."""
    
    _models = {}
    
    def __init_subclass__(cls, *, table_name=None, **kwargs):
        super().__init_subclass__(**kwargs)
        cls._table = table_name or cls.__name__.lower()
        cls._fields = {}
        
        # Collect field descriptors
        for name, value in cls.__dict__.items():
            if isinstance(value, Field):
                cls._fields[name] = value
        
        cls._models[cls._table] = cls

class Field:
    def __set_name__(self, owner, name):
        self.name = name
        self.private_name = f'_field_{name}'
    
    def __get__(self, obj, type=None):
        if obj is None:
            return self
        return getattr(obj, self.private_name, None)
    
    def __set__(self, obj, value):
        setattr(obj, self.private_name, value)

class User(Model, table_name="users"):
    name = Field()
    email = Field()

print(User._table)   # 'users'
print(User._fields)  # {'name': <Field>, 'email': <Field>}
```

## Property Factory Pattern

```python
def validated_property(validator):
    """Create a validated property using __set_name__."""
    
    class ValidatedDescriptor:
        def __set_name__(self, owner, name):
            self.name = name
            self.private = f'_{name}'
        
        def __get__(self, obj, type=None):
            if obj is None:
                return self
            return getattr(obj, self.private, None)
        
        def __set__(self, obj, value):
            if not validator(value):
                raise ValueError(f"Invalid value for {self.name}")
            setattr(obj, self.private, value)
    
    return ValidatedDescriptor()

class Config:
    port = validated_property(lambda x: 0 < x < 65536)
    host = validated_property(lambda x: isinstance(x, str))

c = Config()
c.port = 8080  # OK
c.port = -1    # ValueError!
```

## Why This Matters

These hooks enable:
- Clean framework design
- Automatic registration
- Descriptor automation
- Generic class syntax
- Metaclass-free customization

Ready for #24?
