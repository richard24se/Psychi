# Regular Expressions Python 🔍

> Pattern matching con re.

---

## Básico

```python
import re


text = "Contact: john@email.com or jane@company.org"

# Search
match = re.search(r'\w+@\w+\.\w+', text)
if match:
    print(match.group())  # john@email.com

# Find all
emails = re.findall(r'\w+@\w+\.\w+', text)
# ['john@email.com', 'jane@company.org']

# Match (inicio del string)
if re.match(r'Contact', text):
    print("Starts with Contact")
```

---

## Compiled Patterns

```python
EMAIL_PATTERN = re.compile(r'''
    [\w.+-]+      # Username
    @             # @
    [\w.-]+       # Domain
    \.            # .
    [a-zA-Z]{2,}  # TLD
''', re.VERBOSE)

# Reutilizar
emails = EMAIL_PATTERN.findall(text)
```

---

## Groups

```python
pattern = r'(\w+)@(\w+)\.(\w+)'
match = re.search(pattern, "john@example.com")

print(match.group(0))  # john@example.com (full match)
print(match.group(1))  # john
print(match.group(2))  # example
print(match.groups())  # ('john', 'example', 'com')

# Named groups
pattern = r'(?P<user>\w+)@(?P<domain>\w+)'
match = re.search(pattern, "john@example.com")
print(match.group('user'))  # john
```

---

## Replace

```python
# Simple
result = re.sub(r'\d+', '#', "Order 123")  # "Order #"

# Con función
def double(match):
    return str(int(match.group()) * 2)

result = re.sub(r'\d+', double, "5 + 3")  # "10 + 6"
```

---

## Conceptos Relacionados

- [[Input Validation]] - Validation
- [[String Formatting]] - Strings
- [[Data Parsing]] - Parsing
- [[Software Engineering]] - Índice

---

*"When in doubt, compile the pattern."*
