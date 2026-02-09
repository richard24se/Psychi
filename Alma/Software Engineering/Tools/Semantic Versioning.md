# Semantic Versioning 🏷️

> Versionar software de forma semántica.

---

## Formato

```
MAJOR.MINOR.PATCH

2.4.1
│ │ │
│ │ └─ Bug fixes (backward compatible)
│ └─── New features (backward compatible)
└───── Breaking changes
```

---

## Ejemplos

```
1.0.0 → 1.0.1  # Bug fix
1.0.1 → 1.1.0  # New feature
1.1.0 → 2.0.0  # Breaking change
```

---

## Metadata

```
1.0.0-alpha      # Pre-release
1.0.0-beta.1     # Beta
1.0.0-rc.1       # Release candidate
1.0.0+build.123  # Build metadata
```

---

## Python Versioning

```toml
# pyproject.toml
[project]
version = "2.1.0"

# Dynamic with setuptools_scm
[project]
dynamic = ["version"]

[tool.setuptools_scm]
```

---

## Conventional Commits

```bash
feat: add user authentication     # → MINOR
fix: correct password validation  # → PATCH
feat!: change API response format # → MAJOR

# Scopes
feat(auth): add OAuth support
fix(db): resolve connection leak
```

---

## Tools

```bash
# Python
pip install bump2version

# Node
npm version minor
npm version major

# Changelog generation
pip install commitizen
cz bump
```

---

## Conceptos Relacionados

- [[Git Advanced]] - Tags
- [[CI-CD Pipelines]] - Release
- [[API Versioning]] - APIs
- [[Software Engineering]] - Índice

---

*"Version numbers mean something."*
