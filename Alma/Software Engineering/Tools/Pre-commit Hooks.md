# Pre-commit Hooks 🔗

> Automatizar checks antes de commit.

---

## Setup

```bash
pip install pre-commit
```

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
  
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.1.6
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.7.0
    hooks:
      - id: mypy
        additional_dependencies: [pydantic]
  
  - repo: local
    hooks:
      - id: pytest
        name: pytest
        entry: pytest tests/ -x
        language: system
        pass_filenames: false
        always_run: true
```

---

## Comandos

```bash
# Instalar hooks
pre-commit install

# Run en todos los archivos
pre-commit run --all-files

# Skip hooks (emergencia)
git commit --no-verify
```

---

## Custom Hooks

```yaml
- repo: local
  hooks:
    - id: check-secrets
      name: Check for secrets
      entry: python scripts/check_secrets.py
      language: system
      types: [python]
```

---

## Conceptos Relacionados

- [[Git Advanced]] - Git
- [[Ruff Linting]] - Linting
- [[CI-CD Pipelines]] - CI
- [[Software Engineering]] - Índice

---

*"Quality gates before commit."*
