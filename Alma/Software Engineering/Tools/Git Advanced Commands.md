# Git Advanced Commands 📝

> Git avanzado: rebase interactivo, bisect, worktree, hooks.

---

## Rebase Interactivo

```bash
# Reescribir últimos 5 commits
git rebase -i HEAD~5

# Commands
pick   abc1234 feat: add login
squash def5678 fix: typo in login
fixup  ghi9012 fix: another typo
reword jkl3456 chore: cleanup
```

---

## Git Bisect

```bash
git bisect start
git bisect bad              # Current commit is bad
git bisect good v1.0.0      # This version was good
# Git checks out middle commit
git bisect good             # or bad
# Repeat until found
git bisect reset
```

---

## Git Worktree

```bash
# Work on multiple branches simultaneously
git worktree add ../feature-branch feature/new-ui
git worktree list
git worktree remove ../feature-branch
```

---

## Git Hooks

```bash
# .git/hooks/pre-commit
#!/bin/sh
python -m pytest tests/ --quiet
if [ $? -ne 0 ]; then
    echo "Tests failed. Commit aborted."
    exit 1
fi
```

---

## Comandos Útiles

```bash
git log --oneline --graph --all -20
git stash push -m "WIP: feature X"
git cherry-pick abc1234
git reflog  # Recovery
git clean -fd  # Remove untracked
```

---

## Conceptos Relacionados

- [[GitHub Actions]] - GitHub CI/CD
- [[DevSecOps Pipeline]] - Pipeline

---

*"Git: time travel for your code."*
