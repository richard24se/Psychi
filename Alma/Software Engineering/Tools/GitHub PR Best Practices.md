# GitHub PR Best Practices 🔀

> Mejores prácticas para Pull Requests.

---

## PR Size

| Size | Lines Changed | Review Time |
|------|-------------|-------------|
| ✅ Small | < 200 | 15 min |
| ⚠️ Medium | 200-400 | 30-60 min |
| ❌ Large | 400+ | Too much |

---

## Template

```markdown
## Description
Brief description of changes.

## Type
- [ ] Feature
- [ ] Bug fix
- [ ] Refactor
- [ ] Documentation

## Changes
- Added X to handle Y
- Updated Z component
- Removed deprecated W

## Testing
- [ ] Unit tests added
- [ ] Integration tests pass
- [ ] Manual testing done

## Screenshots (if UI)
```

---

## Code Review Checklist

| Check | Qué Buscar |
|-------|-----------|
| Logic | Correctness, edge cases |
| Security | Input validation, SQL injection |
| Performance | N+1 queries, unnecessary loops |
| Tests | Coverage, meaningful assertions |
| Style | Naming, consistency |
| Documentation | Comments on why, not what |

---

## Conceptos Relacionados

- [[Git Advanced Commands]] - Git
- [[GitHub Actions]] - CI/CD
- [[Conventional Commits]] - Commit format

---

*"A good PR reviews itself."*
