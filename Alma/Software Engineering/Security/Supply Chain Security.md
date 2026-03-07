# Supply Chain Security 📦

> Seguridad de la cadena de suministro de software.

---

## Dependency Security

```bash
# Python
pip-audit                    # Audit dependencies
safety check                 # Check known vulns
pip install --require-hashes  # Verify integrity

# Node.js
npm audit
npm audit fix

# Go
govulncheck ./...
```

---

## SBOM (Software Bill of Materials)

```bash
# Generar SBOM
syft dir:. -o spdx-json > sbom.json
syft myimage:latest -o cyclonedx-json > sbom.json

# Scan SBOM
grype sbom:sbom.json
```

---

## Signing

```bash
# Container signing (cosign)
cosign sign myregistry/myapp:latest
cosign verify myregistry/myapp:latest

# Git commit signing
git config --global commit.gpgsign true
```

---

## Conceptos Relacionados

- [[Container Security]] - Container
- [[GitHub Actions]] - CI security
- [[SonarQube Code Quality]] - Code quality

---

*"Trust but verify your supply chain."*
