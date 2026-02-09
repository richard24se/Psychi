# Collections Module 📚

> Estructuras de datos especializadas.

---

## defaultdict

```python
from collections import defaultdict


# Default value automático
word_count = defaultdict(int)
for word in ["a", "b", "a", "c", "a"]:
    word_count[word] += 1
# {'a': 3, 'b': 1, 'c': 1}

# Listas por defecto
groups = defaultdict(list)
for item in items:
    groups[item.category].append(item)
```

---

## Counter

```python
from collections import Counter


# Conteo
words = ["a", "b", "a", "c", "a", "b"]
counter = Counter(words)
# Counter({'a': 3, 'b': 2, 'c': 1})

# Más comunes
counter.most_common(2)  # [('a', 3), ('b', 2)]

# Operaciones
counter1 + counter2  # Suma
counter1 - counter2  # Resta
```

---

## deque

```python
from collections import deque


# Cola de doble extremo
queue = deque(maxlen=5)
queue.append("a")      # Derecha
queue.appendleft("b")  # Izquierda
queue.pop()            # Desde derecha
queue.popleft()        # Desde izquierda

# Rotación
queue.rotate(1)   # Rotar derecha
queue.rotate(-1)  # Rotar izquierda
```

---

## namedtuple

```python
from collections import namedtuple


Point = namedtuple('Point', ['x', 'y'])
p = Point(3, 4)
print(p.x, p.y)  # 3 4

# Con defaults (Python 3.7+)
Point = namedtuple('Point', ['x', 'y'], defaults=[0, 0])
```

---

## OrderedDict

```python
from collections import OrderedDict


# Python 3.7+ dict ya es ordenado, pero...
od = OrderedDict()
od.move_to_end('key')  # Mover al final
od.popitem(last=False)  # Pop del inicio
```

---

## Conceptos Relacionados

- [[Dataclasses]] - Data structures
- [[Generators Iterators]] - Iterators
- [[Type Hints Advanced]] - Types
- [[Software Engineering]] - Índice

---

*"The right collection for the job."*
