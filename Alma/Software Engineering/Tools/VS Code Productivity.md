# VS Code Productivity 💻

> Atajos, extensiones, y configuraciones para VS Code.

---

## Atajos Esenciales

| Atajo | Acción |
|-------|--------|
| `Ctrl+P` | Quick Open file |
| `Ctrl+Shift+P` | Command Palette |
| `Ctrl+D` | Select next occurrence |
| `Ctrl+Shift+L` | Select all occurrences |
| `Alt+Up/Down` | Move line up/down |
| `Ctrl+/` | Toggle comment |
| `Ctrl+Shift+K` | Delete line |
| `Ctrl+\` ` | Toggle terminal |
| `F12` | Go to definition |
| `Shift+F12` | Find all references |

---

## Multi-Cursor

```
Alt + Click     → Add cursor
Ctrl + Alt + ↑  → Add cursor above
Ctrl + D        → Select next match
Ctrl + Shift + L → Select all matches
```

---

## Extensions

| Extension | Uso |
|-----------|-----|
| **Python** | Python support |
| **Pylance** | Type checking |
| **ESLint** | JS linting |
| **GitLens** | Git blame/history |
| **Thunder Client** | API testing |
| **Docker** | Docker management |
| **Remote SSH** | Remote development |

---

## settings.json

```json
{
  "editor.fontSize": 14,
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "python.defaultInterpreterPath": ".venv/bin/python",
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff"
  }
}
```

---

## Conceptos Relacionados

- [[Git Advanced Commands]] - Git
- [[Linux Essential Commands]] - Terminal
- [[Conventional Commits]] - Commits

---

*"Know your tools, multiply your speed."*
