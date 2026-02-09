# Git Advanced 🌿

> Comandos avanzados para control de versiones.

---

## Branching Strategies

```
┌─────────────────────────────────────────────────────────────────┐
│                     Git Flow vs Trunk-Based                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Git Flow:                  Trunk-Based:                        │
│  main ────────────────      main ─●─●─●─●─●─●─●─                │
│    └─ develop ─────────        └─ feature (short)               │
│         └─ feature/xxx                                          │
│         └─ release/1.0                                          │
│         └─ hotfix/xxx                                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Interactive Rebase

```bash
# Últimos 5 commits
git rebase -i HEAD~5

# pick   abc1234 Commit 1  (mantener)
# squash abc1235 Commit 2  (combinar con anterior)
# reword abc1236 Commit 3  (editar mensaje)
# edit   abc1237 Commit 4  (pausar para editar)
# drop   abc1238 Commit 5  (eliminar)

# Rebase onto main
git rebase main

# Continuar después de resolver conflictos
git rebase --continue
git rebase --abort  # Cancelar
```

---

## Cherry-Pick

```bash
# Traer commit específico a branch actual
git cherry-pick abc1234

# Múltiples commits
git cherry-pick abc1234 def5678

# Sin commit (solo cambios staged)
git cherry-pick -n abc1234
```

---

## Stash

```bash
# Guardar cambios temporalmente
git stash
git stash save "WIP: nueva feature"

# Listar stashes
git stash list

# Aplicar
git stash apply        # Mantiene en stash
git stash pop          # Remueve de stash
git stash apply stash@{2}

# Crear branch desde stash
git stash branch new-feature

# Ver contenido
git stash show -p stash@{0}
```

---

## Bisect (Debug)

```bash
# Encontrar commit que introdujo bug
git bisect start
git bisect bad            # Commit actual es malo
git bisect good v1.0.0    # v1.0.0 era bueno

# Git hace checkout a commit intermedio
# Probar si el bug existe
git bisect good  # o
git bisect bad

# Repetir hasta encontrar el commit culpable
git bisect reset  # Terminar
```

---

## Reflog (Recovery)

```bash
# Ver historial de HEAD
git reflog

# Recuperar commit "perdido"
git checkout HEAD@{5}
git branch recovered HEAD@{5}

# Deshacer reset
git reset --hard HEAD@{1}
```

---

## Hooks

```bash
# .git/hooks/pre-commit
#!/bin/bash
# Ejecutar tests antes de commit
python -m pytest tests/ -q
if [ $? -ne 0 ]; then
    echo "Tests failed, commit blocked"
    exit 1
fi
```

---

## Comandos Útiles

```bash
# Log bonito
git log --oneline --graph --all

# Buscar en commits
git log --grep="fix"
git log -S "function_name"

# Blame con ignorar whitespace
git blame -w file.py

# Diff de staged
git diff --staged

# Reset suave (mantiene cambios)
git reset --soft HEAD~1

# Clean untracked
git clean -fd

# Archive
git archive --format=zip HEAD > release.zip
```

---

## Conceptos Relacionados

- [[CI-CD Pipelines]] - Integración con Git
- [[Code Review Best Practices]] - PRs
- [[Trunk Based Development]] - Estrategia
- [[Software Engineering]] - Índice principal

---

*"Master Git, master your codebase."*
