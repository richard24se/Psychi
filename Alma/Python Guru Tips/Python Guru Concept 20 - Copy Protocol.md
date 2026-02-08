# Python Guru Concept #20: The Copy Protocol (Shallow vs Deep Copy)

Understanding how Python copies objects is essential for avoiding subtle bugs when working with mutable data structures.

## Assignment is Not Copying

```python
original = [1, 2, [3, 4]]
assigned = original

assigned[0] = 100
assigned[2][0] = 300

print(original)  # [100, 2, [300, 4]] - Both changed!
print(original is assigned)  # True - Same object
```

## Shallow Copy

```python
import copy

original = [1, 2, [3, 4]]
shallow = copy.copy(original)
# Or: shallow = original.copy()
# Or: shallow = list(original)
# Or: shallow = original[:]

shallow[0] = 100        # Only affects shallow
shallow[2][0] = 300     # Affects BOTH!

print(original)  # [1, 2, [300, 4]]
print(shallow)   # [100, 2, [300, 4]]
print(original[2] is shallow[2])  # True - Nested list is shared
```

## Deep Copy

```python
import copy

original = [1, 2, [3, 4]]
deep = copy.deepcopy(original)

deep[2][0] = 300

print(original)  # [1, 2, [3, 4]] - Unchanged!
print(deep)      # [1, 2, [300, 4]]
print(original[2] is deep[2])  # False - Completely independent
```

## Customizing Copy Behavior

```python
import copy

class Connection:
    _counter = 0
    
    def __init__(self, name):
        self.name = name
        Connection._counter += 1
        self.id = Connection._counter
    
    def __copy__(self):
        # Shallow copy: share the connection, new instance
        new = Connection.__new__(Connection)
        new.name = self.name
        new.id = self.id  # Keep same ID
        return new
    
    def __deepcopy__(self, memo):
        # Deep copy: create new connection
        new = Connection(self.name)  # Gets new ID
        return new

conn = Connection("main")
shallow = copy.copy(conn)
deep = copy.deepcopy(conn)

print(conn.id, shallow.id, deep.id)  # 1, 1, 2
```

## The `memo` Dictionary

```python
import copy

class Node:
    def __init__(self, value, neighbors=None):
        self.value = value
        self.neighbors = neighbors or []
    
    def __deepcopy__(self, memo):
        # Handle circular references
        if id(self) in memo:
            return memo[id(self)]
        
        # Create new node
        new_node = Node(self.value)
        memo[id(self)] = new_node  # Register before copying neighbors
        
        # Deep copy neighbors
        new_node.neighbors = [copy.deepcopy(n, memo) for n in self.neighbors]
        return new_node

# Circular graph
a = Node("A")
b = Node("B")
a.neighbors = [b]
b.neighbors = [a]

copied = copy.deepcopy(a)
print(copied.neighbors[0].neighbors[0] is copied)  # True - Circular maintained
```

## Copy and Immutables

```python
import copy

# Immutables are not copied (optimization)
num = 42
num_copy = copy.deepcopy(num)
print(num is num_copy)  # True - Same object

string = "hello"
string_copy = copy.deepcopy(string)
print(string is string_copy)  # True - Same object

# Tuples: deepcopy only if contain mutables
t1 = (1, 2, 3)
t1_copy = copy.deepcopy(t1)
print(t1 is t1_copy)  # True - No mutables

t2 = (1, 2, [3, 4])
t2_copy = copy.deepcopy(t2)
print(t2 is t2_copy)  # False - Contains mutable
```

## Common Copy Patterns

```python
# Dict copying
original = {'a': [1, 2], 'b': [3, 4]}

shallow = original.copy()  # or dict(original)
shallow['a'][0] = 100
print(original['a'])  # [100, 2] - Affected!

deep = copy.deepcopy(original)
deep['a'][0] = 200
print(original['a'])  # [100, 2] - Unaffected

# Set copying
s1 = {1, 2, 3}
s2 = s1.copy()  # Shallow, but sets only hold immutables

# DataFrame copying (pandas)
import pandas as pd
df = pd.DataFrame({'a': [1, 2, 3]})
df_copy = df.copy(deep=True)  # Explicit deep copy
```

## Pickle-based Deep Copy Alternative

```python
import pickle

def pickle_deepcopy(obj):
    """Deep copy via serialization."""
    return pickle.loads(pickle.dumps(obj))

# Works for picklable objects
data = {'nested': [1, 2, {'deep': [3, 4]}]}
copied = pickle_deepcopy(data)
```

## Performance Considerations

```python
import copy
import timeit

data = {'a': [1, 2, 3] * 1000}

# Shallow copy is fast
timeit.timeit(lambda: data.copy(), number=10000)  # Fast

# Deep copy is slower
timeit.timeit(lambda: copy.deepcopy(data), number=10000)  # Slower

# For specific structures, manual copy can be faster
def manual_deep(d):
    return {'a': list(d['a'])}

timeit.timeit(lambda: manual_deep(data), number=10000)  # Fastest
```

## Why This Matters

Understanding copying helps you:
- Avoid mutation bugs
- Implement undo functionality
- Create test fixtures
- Work with mutable defaults
- Optimize memory usage

Ready for #21?
