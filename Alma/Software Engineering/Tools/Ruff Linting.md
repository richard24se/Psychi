# Ruff Linting ⚡

> Linter y formatter ultra-rápido para Python.

---

## Instalación

```bash
pip install ruff
```

---

## Configuración

```toml
# pyproject.toml
[tool.ruff]
target-version = "py311"
line-length = 100

[tool.ruff.lint]
select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings
    "F",   # Pyflakes
    "I",   # isort
    "B",   # flake8-bugbear
    "C4",  # flake8-comprehensions
    "UP",  # pyupgrade
]
ignore = ["E501"]  # line too long

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101"]  # allow assert

[tool.ruff.lint.isort]
known-first-party = ["my_package"]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
```

---

## Comandos

```bash
# Lint
ruff check .

# Fix automático
ruff check --fix .

# Format
ruff format .

# Watch mode
ruff check --watch .
```

---

## VS Code

```json
{
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.codeActionsOnSave": {
        "source.fixAll.ruff": true
    }
}
```

---

## Conceptos Relacionados

- [[Pre-commit Hooks]] - Hooks
- [[Black Formatter]] - Alternative
- [[Mypy]] - Type checking
- [[Software Engineering]] - Índice

---

*"10-100x faster than alternatives."*
