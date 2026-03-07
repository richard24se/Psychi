# Container Security 🐳🔒

> Seguridad en contenedores Docker y Kubernetes.

---

## Docker Security

```dockerfile
# ✅ Non-root user
FROM python:3.12-slim
RUN adduser --disabled-password --no-create-home appuser
USER appuser

# ✅ Read-only filesystem
# docker run --read-only myapp

# ✅ Drop capabilities
# docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE myapp
```

---

## Image Scanning

```bash
# Trivy
trivy image myapp:latest
trivy image --severity HIGH,CRITICAL myapp:latest

# Snyk
snyk container test myapp:latest
```

---

## K8s Security

```yaml
spec:
  containers:
  - name: app
    securityContext:
      runAsNonRoot: true
      runAsUser: 1000
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
```

---

## Conceptos Relacionados

- [[Docker Multi-Stage Builds]] - Docker
- [[Kubernetes Deployments]] - K8s
- [[OWASP Top 10 Security]] - OWASP

---

*"Secure your containers like your applications."*
