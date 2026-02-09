# Git Workflows 🌿

> Estrategias de branching y colaboración.

---

## Git Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                       Git Flow                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  main    ────●────────────────●────────────●───── (releases)    │
│              ↑                ↑            ↑                     │
│  develop ──●─┴──●──●──●──●──●─┴──●──●──●──●┴──── (integration)  │
│            ↑      ↑  ↑                                          │
│  feature ──┘      │  └── feature/other                          │
│               feature/new                                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Trunk-Based Development

```
┌─────────────────────────────────────────────────────────────────┐
│                   Trunk-Based Development                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  main  ──●──●──●──●──●──●──●──●──●──●──●──●──●── (always deploy)│
│              ↑      ↑              ↑                             │
│  short  ─────┘      │              └── feature (1-2 days max)   │
│  lived              └── bugfix                                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Comandos Comunes

```bash
# Feature branch
git checkout -b feature/user-auth
git push -u origin feature/user-auth

# Merge actualizado
git fetch origin
git merge origin/main

# Squash merge
git checkout main
git merge --squash feature/user-auth

# Rebase interactive
git rebase -i HEAD~3
```

---

## Conventional Commits

```bash
feat: add user login
fix: correct password validation
docs: update README
refactor: simplify auth flow
test: add login tests
chore: update dependencies
```

---

## Conceptos Relacionados

- [[Git Advanced]] - Advanced git
- [[CI-CD Pipelines]] - Automation
- [[Semantic Versioning]] - Versioning
- [[Software Engineering]] - Índice

---

*"Choose a workflow, stick to it."*
