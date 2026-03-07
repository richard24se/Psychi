# Regex Patterns 🔍

> Expresiones regulares: patrones comunes y cheatsheet.

---

## Cheatsheet

| Pattern | Significado |
|---------|-------------|
| `.` | Any character |
| `\d` | Digit [0-9] |
| `\w` | Word char [a-zA-Z0-9_] |
| `\s` | Whitespace |
| `*` | 0 or more |
| `+` | 1 or more |
| `?` | 0 or 1 |
| `{3}` | Exactly 3 |
| `{2,5}` | Between 2-5 |
| `^` | Start of string |
| `$` | End of string |
| `(...)` | Capture group |
| `(?:...)` | Non-capture group |
| `(?=...)` | Lookahead |
| `\|` | OR |

---

## Patrones Comunes

```python
import re

# Email
email = r'^[\w\.-]+@[\w\.-]+\.\w{2,}$'

# URL
url = r'https?://[\w\.-]+\.[\w]{2,}(/[\w\.-]*)*'

# Phone
phone = r'\+?\d{1,3}[\s-]?\d{3,4}[\s-]?\d{4}'

# IP Address
ip = r'\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b'

# Validate
if re.match(email, "user@example.com"):
    print("Valid email")

# Find all
urls = re.findall(url, text)

# Replace
clean = re.sub(r'<[^>]+>', '', html_text)  # Strip HTML tags
```

---

## Conceptos Relacionados

- [[Python Type Hints]] - Python
- [[API Security]] - Input validation
- [[Pydantic Models]] - Validation

---

*"Regex: write once, debug forever."*
