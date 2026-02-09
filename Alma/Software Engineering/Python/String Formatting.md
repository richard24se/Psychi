# String Formatting Python 📝

> Formateo moderno de strings.

---

## f-strings (Recomendado)

```python
name = "John"
age = 30

# Básico
message = f"Hello, {name}! You are {age} years old."

# Expresiones
message = f"Next year you'll be {age + 1}"

# Formato numérico
price = 19.99
formatted = f"Price: ${price:.2f}"

# Padding
number = 42
padded = f"{number:05d}"  # "00042"

# Alignment
text = f"{'left':<10}|{'center':^10}|{'right':>10}"

# Debug (Python 3.8+)
x = 10
print(f"{x=}")  # "x=10"
```

---

## Format Specifiers

```python
# Números
f"{1234567:,}"        # "1,234,567"
f"{0.75:.1%}"         # "75.0%"
f"{255:x}"            # "ff" (hex)
f"{255:b}"            # "11111111" (binary)

# Floats
f"{3.14159:.2f}"      # "3.14"
f"{1e6:.2e}"          # "1.00e+06"

# Dates
from datetime import datetime
now = datetime.now()
f"{now:%Y-%m-%d}"     # "2024-01-15"
```

---

## Template Strings (para user input)

```python
from string import Template


# Seguro para input de usuario
template = Template("Hello, $name!")
result = template.safe_substitute(name=user_input)
```

---

## Multiline

```python
sql = f"""
SELECT *
FROM users
WHERE id = {user_id}
AND status = '{status}'
"""
```

---

## Conceptos Relacionados

- [[Logging Best Practices]] - Formatting logs
- [[Input Validation]] - Security
- [[Python Basics]] - Fundamentals
- [[Software Engineering]] - Índice

---

*"f-strings are the way."*
