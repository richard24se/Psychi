# Security Testing 🧪

> Testing de seguridad: SAST, DAST, penetration testing.

---

## Tipos

| Tipo | Cuándo | Herramientas |
|------|--------|-------------|
| **SAST** | En CI/CD, pre-deploy | Bandit, SonarQube, Semgrep |
| **DAST** | Post-deploy | OWASP ZAP, Burp Suite |
| **SCA** | Dependencies | Snyk, Dependabot, Safety |
| **Pentest** | Periódico | Manual + tools |

---

## Bandit (Python SAST)

```bash
pip install bandit
bandit -r src/ -f json -o bandit-report.json

# En CI
bandit -r src/ --severity-level medium --confidence-level high
```

---

## Safety (Dependency Check)

```bash
pip install safety
safety check --full-report

# pip-audit (alternativa)
pip install pip-audit
pip-audit
```

---

## OWASP ZAP (DAST)

```bash
docker run -t owasp/zap2docker-stable zap-api-scan.py \
  -t https://api.example.com/openapi.json \
  -f openapi
```

---

## Conceptos Relacionados

- [[OWASP Top 10 Security]] - OWASP
- [[SonarQube Code Quality]] - SAST
- [[Jenkins Pipelines]] - CI security

---

*"Security testing: find vulnerabilities before attackers do."*
