# DevSecOps Pipeline 🔐

> Integrar seguridad en todo el ciclo de desarrollo.

---

## Security Gates

```
Code → SAST → Build → Image Scan → Deploy → DAST → Monitor
         ↓              ↓              ↓
   Fix vulns        Fix image       Fix runtime
```

---

## GitHub Actions Security

```yaml
name: Security Pipeline
on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: SAST (Semgrep)
        uses: returntocorp/semgrep-action@v1
      
      - name: Dependency Check
        run: pip-audit --strict
      
      - name: Build Image
        run: docker build -t myapp:${{ github.sha }} .
      
      - name: Container Scan (Trivy)
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:${{ github.sha }}
          severity: 'CRITICAL,HIGH'
          exit-code: '1'
      
      - name: Secret Scan (Gitleaks)
        uses: gitleaks/gitleaks-action@v2
```

---

## Shift Left

| Fase | Herramienta | Costo de Fix |
|------|-----------|-------------|
| Design | Threat modeling | $1 |
| Code | SAST, linting | $10 |
| Build | SCA, image scan | $100 |
| Test | DAST, pentest | $1,000 |
| Production | Incident response | $10,000 |

---

## Conceptos Relacionados

- [[Security Testing]] - Testing
- [[Container Security]] - Containers
- [[GitHub Actions]] - CI/CD
- [[SonarQube Code Quality]] - Code quality

---

*"Security at the speed of DevOps."*
