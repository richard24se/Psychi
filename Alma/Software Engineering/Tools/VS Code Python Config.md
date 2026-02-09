# VS Code Python Config ⚙️

> Configuración óptima para desarrollo Python.

---

## settings.json

```json
{
    // Python
    "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
    "python.analysis.typeCheckingMode": "basic",
    "python.analysis.autoImportCompletions": true,
    
    // Formatting
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.codeActionsOnSave": {
        "source.fixAll.ruff": true,
        "source.organizeImports.ruff": true
    },
    
    // Testing
    "python.testing.pytestEnabled": true,
    "python.testing.pytestArgs": ["tests/"],
    
    // Linting
    "python.linting.enabled": false,  // Use ruff
    
    // Editor
    "editor.rulers": [88, 100],
    "editor.tabSize": 4,
    
    // Files
    "files.exclude": {
        "**/__pycache__": true,
        "**/.pytest_cache": true,
        "**/*.pyc": true
    }
}
```

---

## Extensions

```json
// extensions.json
{
    "recommendations": [
        "ms-python.python",
        "charliermarsh.ruff",
        "ms-python.mypy-type-checker",
        "tamasfe.even-better-toml",
        "ms-azuretools.vscode-docker"
    ]
}
```

---

## launch.json

```json
{
    "configurations": [
        {
            "name": "FastAPI",
            "type": "debugpy",
            "request": "launch",
            "module": "uvicorn",
            "args": ["main:app", "--reload"],
            "jinja": true
        },
        {
            "name": "Pytest",
            "type": "debugpy",
            "request": "launch",
            "module": "pytest",
            "args": ["-xvs"]
        }
    ]
}
```

---

## Conceptos Relacionados

- [[Ruff Linting]] - Linter
- [[Pre-commit Hooks]] - Hooks
- [[FastAPI Zero to Hero]] - Dev
- [[Software Engineering]] - Índice

---

*"Configure once, code smoothly."*
