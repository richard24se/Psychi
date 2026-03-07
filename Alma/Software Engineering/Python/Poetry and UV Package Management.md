# Poetry and UV Package Management 📦

> Gestión moderna de dependencias Python.

---

## Poetry

```bash
# Init
poetry init
poetry add fastapi uvicorn
poetry add --group dev pytest black ruff

# Install & Run
poetry install
poetry run python main.py
poetry shell  # Activate venv

# Export
poetry export -f requirements.txt > requirements.txt
```

---

## UV (ultra fast)

```bash
# Install
pip install uv

# Create project
uv init myproject
cd myproject

# Add dependencies
uv add fastapi
uv add --dev pytest ruff

# Run
uv run python main.py
uv run pytest

# Sync (install all deps)
uv sync
```

---

## Comparación

| Feature | pip | Poetry | UV |
|---------|-----|--------|-----|
| Speed | Slow | Medium | ⚡ Ultra fast |
| Lock file | ❌ | ✅ | ✅ |
| Venv mgmt | Manual | ✅ | ✅ |
| Build | setuptools | ✅ | ✅ |

---

## Conceptos Relacionados

- [[Python Type Hints]] - Python
- [[Docker Multi-Stage Builds]] - Docker + deps
- [[DevSecOps Pipeline]] - CI dependencies

---

*"UV: Python package management at Rust speed."*
