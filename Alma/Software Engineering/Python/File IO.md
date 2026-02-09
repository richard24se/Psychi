# File I/O Python 📁

> Lectura y escritura de archivos.

---

## Text Files

```python
from pathlib import Path


# Lectura
with open("file.txt", "r", encoding="utf-8") as f:
    content = f.read()        # Todo el archivo
    lines = f.readlines()     # Lista de líneas

# Escritura
with open("output.txt", "w", encoding="utf-8") as f:
    f.write("Hello\n")
    f.writelines(["line1\n", "line2\n"])

# Append
with open("log.txt", "a") as f:
    f.write("New entry\n")
```

---

## Pathlib (Moderno)

```python
from pathlib import Path


# Leer
content = Path("file.txt").read_text(encoding="utf-8")

# Escribir
Path("output.txt").write_text("content", encoding="utf-8")

# Operaciones
path = Path("folder/file.txt")
path.parent         # folder
path.name           # file.txt
path.stem           # file
path.suffix         # .txt
path.exists()       # True/False
path.is_file()      # True/False

# Crear directorios
Path("new/folder").mkdir(parents=True, exist_ok=True)
```

---

## JSON

```python
import json


# Leer
with open("data.json") as f:
    data = json.load(f)

# Escribir
with open("output.json", "w") as f:
    json.dump(data, f, indent=2)

# String
json_str = json.dumps(data)
data = json.loads(json_str)
```

---

## Binary

```python
with open("image.png", "rb") as f:
    binary_data = f.read()

with open("copy.png", "wb") as f:
    f.write(binary_data)
```

---

## Conceptos Relacionados

- [[Context Managers]] - With statement
- [[Exception Handling]] - Errors
- [[Python Packaging]] - Resources
- [[Software Engineering]] - Índice

---

*"Always use with statement."*
