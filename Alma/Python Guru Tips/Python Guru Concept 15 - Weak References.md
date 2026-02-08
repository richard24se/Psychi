# Python Guru Concept #15: Weak References

Weak references allow you to refer to objects without preventing garbage collection. They're essential for caches, observer patterns, and avoiding memory leaks.

## The Problem: Strong References

```python
class ExpensiveObject:
    def __init__(self, name):
        self.name = name
    def __del__(self):
        print(f"Deleting {self.name}")

# Strong reference keeps object alive
cache = {}
obj = ExpensiveObject("data")
cache["key"] = obj

del obj
# Object still exists! cache holds a reference
print(cache["key"].name)  # "data"

del cache["key"]
# NOW: Deleting data
```

## Basic Weak References

```python
import weakref

class Data:
    def __init__(self, value):
        self.value = value

obj = Data(42)
weak = weakref.ref(obj)

# Dereference with ()
print(weak())       # <Data object>
print(weak().value) # 42

# After deletion
del obj
print(weak())  # None - object was collected!
```

## Weak Reference Callbacks

```python
import weakref

def on_finalize(ref):
    print(f"Object was garbage collected: {ref}")

obj = Data(42)
weak = weakref.ref(obj, on_finalize)

del obj
# Output: Object was garbage collected: <weakref at 0x...>
```

## WeakValueDictionary: Smart Caches

```python
import weakref

class Image:
    def __init__(self, name):
        self.name = name
        print(f"Loading {name}")
    def __del__(self):
        print(f"Unloading {self.name}")

# Values are weak references
cache = weakref.WeakValueDictionary()

def get_image(name):
    if name not in cache:
        cache[name] = Image(name)
    return cache[name]

img = get_image("photo.jpg")  # Loading photo.jpg
img2 = get_image("photo.jpg")  # Returns cached
print(img is img2)  # True

del img, img2
# Unloading photo.jpg - automatically removed from cache!
print(dict(cache))  # {}
```

## WeakKeyDictionary: Associate Data with Objects

```python
import weakref

# Attach data to objects without modifying them
metadata = weakref.WeakKeyDictionary()

class User:
    def __init__(self, name):
        self.name = name

user = User("Alice")
metadata[user] = {"last_login": "2024-01-01", "score": 100}

print(metadata[user])  # {'last_login': '2024-01-01', 'score': 100}

del user
# Metadata automatically cleaned up!
print(len(metadata))  # 0
```

## WeakSet

```python
import weakref

class Observer:
    def __init__(self, name):
        self.name = name
    def notify(self, message):
        print(f"{self.name} received: {message}")

class Subject:
    def __init__(self):
        self.observers = weakref.WeakSet()
    
    def attach(self, observer):
        self.observers.add(observer)
    
    def notify_all(self, message):
        for obs in self.observers:
            obs.notify(message)

subject = Subject()
obs1 = Observer("Observer1")
obs2 = Observer("Observer2")

subject.attach(obs1)
subject.attach(obs2)

subject.notify_all("Hello!")
# Observer1 received: Hello!
# Observer2 received: Hello!

del obs1
subject.notify_all("Goodbye!")
# Observer2 received: Goodbye!
# obs1 was automatically removed
```

## Weak References and `__slots__`

```python
# Objects with __slots__ don't support weak references by default

class NoWeakRef:
    __slots__ = ['value']

# This raises TypeError:
# weakref.ref(NoWeakRef())

# Add __weakref__ to slots to enable
class WithWeakRef:
    __slots__ = ['value', '__weakref__']

obj = WithWeakRef()
weak = weakref.ref(obj)  # Works!
```

## Weak References to Methods

```python
import weakref

class Example:
    def method(self):
        print("Called!")

obj = Example()

# This doesn't work as expected - bound methods are recreated each time
weak_method = weakref.ref(obj.method)
print(weak_method())  # None! Method was immediately collected

# Use WeakMethod instead
weak_method = weakref.WeakMethod(obj.method)
print(weak_method())  # <bound method Example.method>
weak_method()()       # "Called!"

del obj
print(weak_method())  # None
```

## finalize: Destructor Callbacks

```python
import weakref

class Resource:
    def __init__(self, name):
        self.name = name
        self._finalizer = weakref.finalize(
            self, 
            self._cleanup, 
            name
        )
    
    @staticmethod
    def _cleanup(name):
        print(f"Cleaning up {name}")
    
    def close(self):
        self._finalizer()  # Trigger cleanup manually
    
    @property
    def closed(self):
        return not self._finalizer.alive

r = Resource("connection")
r.close()  # Cleaning up connection
print(r.closed)  # True
```

## Why This Matters

Weak references solve:
- Memory leaks in caches
- Observer pattern circular refs
- Parent-child relationships
- Large object lifecycle management
- Plugin/extension systems

Ready for #16?
