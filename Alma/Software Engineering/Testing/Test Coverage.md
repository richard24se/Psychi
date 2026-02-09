# Test Coverage 📊

> Medir cobertura de tests.

---

## pytest-cov

```bash
pip install pytest-cov
```

```bash
# Run with coverage
pytest --cov=src --cov-report=html

# Terminal report
pytest --cov=src --cov-report=term-missing

# Multiple reports
pytest --cov=src --cov-report=html --cov-report=xml
```

---

## Configuration

```toml
# pyproject.toml
[tool.coverage.run]
source = ["src"]
branch = true
omit = [
    "*/tests/*",
    "*/__init__.py"
]

[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",
    "if TYPE_CHECKING:",
    "raise NotImplementedError"
]
fail_under = 80
show_missing = true
```

---

## CI Integration

```yaml
# .github/workflows/test.yml
- name: Run tests with coverage
  run: pytest --cov=src --cov-report=xml

- name: Upload coverage to Codecov
  uses: codecov/codecov-action@v3
  with:
    files: ./coverage.xml
```

---

## Coverage Types

```
┌─────────────────────────────────────────────────────────────────┐
│                    Coverage Types                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Line       │  Branch      │  Path                              │
│  ────       │  ──────      │  ────                              │
│  % lines    │  % branches  │  % execution paths                │
│  executed   │  (if/else)   │  (combinaciones)                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Best Practices

- Aim for 80%+
- Branch coverage > line coverage
- Cover edge cases
- Don't test just for coverage

---

## Conceptos Relacionados

- [[Pytest Advanced]] - Testing
- [[CI-CD Pipelines]] - Automation
- [[TDD - Test Driven Development]] - TDD
- [[Software Engineering]] - Índice

---

*"Measure what you test."*
