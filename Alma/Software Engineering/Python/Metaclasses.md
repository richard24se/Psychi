# Metaclasses 🧬

> Clases que crean clases.

---

## Básico

```python
class Meta(type):
    """Metaclass que agrega logging."""
    
    def __new__(mcs, name, bases, namespace):
        # Agregar atributo a la clase
        namespace['created_by'] = 'Meta'
        
        # Crear la clase
        cls = super().__new__(mcs, name, bases, namespace)
        print(f"Created class: {name}")
        return cls


class MyClass(metaclass=Meta):
    pass


print(MyClass.created_by)  # 'Meta'
```

---

## Singleton Metaclass

```python
class SingletonMeta(type):
    _instances = {}
    
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]


class Database(metaclass=SingletonMeta):
    def __init__(self, url: str):
        self.url = url


db1 = Database("postgres://...")
db2 = Database("mysql://...")  
assert db1 is db2  # True
```

---

## Validación Automática

```python
class ValidatedMeta(type):
    def __new__(mcs, name, bases, namespace):
        # Validar que métodos abstractos estén implementados
        for key, value in namespace.items():
            if callable(value) and hasattr(value, '_validate'):
                print(f"Validating {key}")
        
        return super().__new__(mcs, name, bases, namespace)
```

---

## Conceptos Relacionados

- [[Decorators Advanced]] - Alternativa común
- [[Singleton Pattern]] - Patrón singleton
- [[Software Engineering]] - Índice

---

*"Metaclasses: Classes of classes."*
