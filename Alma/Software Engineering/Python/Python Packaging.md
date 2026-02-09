# Python Packaging 📦

> Empaquetar y distribuir proyectos Python.

---

## pyproject.toml

```toml
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "my-package"
version = "1.0.0"
description = "My awesome package"
authors = [
    {name = "John Doe", email = "john@example.com"}
]
readme = "README.md"
license = {text = "MIT"}
requires-python = ">=3.10"
dependencies = [
    "fastapi>=0.100.0",
    "pydantic>=2.0.0"
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0.0",
    "black",
    "mypy"
]

[project.scripts]
my-cli = "my_package.cli:main"

[tool.setuptools.packages.find]
where = ["src"]
```

---

## Estructura

```
my-package/
├── src/
│   └── my_package/
│       ├── __init__.py
│       └── main.py
├── tests/
├── pyproject.toml
├── README.md
└── LICENSE
```

---

## Build & Publish

```bash
# Build
pip install build
python -m build

# Upload a PyPI
pip install twine
twine upload dist/*
```

---

## Poetry (Alternativa)

```bash
poetry init
poetry add fastapi
poetry build
poetry publish
```

---

## Conceptos Relacionados

- [[Virtual Environments]] - Envs
- [[uv Package Manager]] - Fast PM
- [[Click CLI]] - CLI
- [[Software Engineering]] - Índice

---

*"Share your code with the world."*
