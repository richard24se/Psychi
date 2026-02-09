# Python Debugging 🐛

> Técnicas de debugging en Python.

---

## pdb

```python
import pdb

def calculate(x, y):
    pdb.set_trace()  # Breakpoint
    result = x + y
    return result


# Python 3.7+
def calculate(x, y):
    breakpoint()  # Más simple
    result = x + y
    return result
```

---

## Comandos pdb

```
n       - next line
s       - step into
c       - continue
l       - list code
p var   - print variable
pp var  - pretty print
w       - where (stack trace)
q       - quit
!expr   - execute Python expression
```

---

## Rich Debugging

```python
from rich import print
from rich.console import Console
from rich.traceback import install

# Better tracebacks
install(show_locals=True)

console = Console()

# Inspect object
console.print(my_object)

# Log with context
console.log("Processing", user_id=123, status="active")
```

---

## icecream

```python
from icecream import ic

def process(x):
    ic(x)  # Prints: ic| x: 5
    
    result = x * 2
    ic(result)  # Prints: ic| result: 10
    
    return result


# Disable in production
from icecream import install
install()  # ic() available everywhere
```

---

## VSCode Debugging

```json
{
    "name": "Debug Current File",
    "type": "debugpy",
    "request": "launch",
    "program": "${file}",
    "console": "integratedTerminal"
}
```

---

## Conceptos Relacionados

- [[Logging Best Practices]] - Logging
- [[Pytest Advanced]] - Test debugging
- [[VS Code Python Config]] - VS Code
- [[Software Engineering]] - Índice

---

*"Print statements are not debugging."*
