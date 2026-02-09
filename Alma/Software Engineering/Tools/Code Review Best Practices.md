# Code Review Best Practices 👀

> Hacer y recibir reviews efectivos.

---

## Como Reviewer

```
┌─────────────────────────────────────────────────────────────────┐
│                    Review Checklist                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ✓ Correctness    - ¿Funciona como debería?                    │
│  ✓ Design         - ¿Sigue patrones del proyecto?              │
│  ✓ Readability    - ¿Es fácil de entender?                     │
│  ✓ Tests          - ¿Hay tests adecuados?                      │
│  ✓ Security       - ¿Hay vulnerabilidades?                     │
│  ✓ Performance    - ¿Hay N+1 queries, loops innecesarios?      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tipos de Comentarios

```markdown
# Blocking (request changes)
🔴 **Request:** Este query es vulnerable a SQL injection.
Por favor usar parametrized queries.

# Suggestion (non-blocking)
🟡 **Suggestion:** Considera extraer esta lógica a un helper.
(no es bloqueante)

# Question
❓ **Question:** ¿Por qué elegiste esta aproximación sobre X?

# Nitpick
🟢 **Nit:** Typo en el nombre de variable.

# Praise
👍 **Nice:** Muy buena solución para manejar el edge case.
```

---

## Como Author

```markdown
# PR Description Template
## What
Brief description of changes

## Why
Motivation and context

## How
Implementation approach

## Testing
How it was tested

## Screenshots (if UI)
```

---

## Reglas

- Review en <24h
- PRs pequeños (<400 líneas)
- Un feature por PR
- No discutir estilo (usar linter)

---

## Conceptos Relacionados

- [[Git Advanced]] - Git
- [[Pre-commit Hooks]] - Quality
- [[TDD - Test Driven Development]] - Testing
- [[Software Engineering]] - Índice

---

*"Review code, not people."*
