# Conventional Commits 📝

> Estándar para mensajes de commit consistentes.

---

## Formato

```
<type>(<scope>): <description>

[body]

[footer]
```

---

## Tipos

| Tipo | Descripción |
|------|-------------|
| **feat** | Nueva feature |
| **fix** | Bug fix |
| **docs** | Documentación |
| **style** | Formato (no lógica) |
| **refactor** | Refactorización |
| **perf** | Performance |
| **test** | Tests |
| **chore** | Maintenance |
| **ci** | CI/CD changes |
| **build** | Build system |

---

## Ejemplos

```
feat(auth): add OAuth2 Google login

fix(api): handle null values in user endpoint

docs(readme): add deployment instructions

refactor(db): extract repository pattern

feat!: drop support for Python 3.8

BREAKING CHANGE: minimum Python version is now 3.10
```

---

## Conceptos Relacionados

- [[Git Advanced Commands]] - Git
- [[GitHub Actions]] - CI/CD
- [[DevSecOps Pipeline]] - Pipeline

---

*"Good commits tell a story."*
