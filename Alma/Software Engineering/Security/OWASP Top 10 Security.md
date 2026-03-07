# OWASP Top 10 Security 🛡️

> Las 10 vulnerabilidades web más críticas según OWASP.

---

## Top 10 (2021)

| # | Vulnerabilidad | Ejemplo |
|---|---------------|---------|
| A01 | Broken Access Control | IDOR, privilege escalation |
| A02 | Cryptographic Failures | Weak encryption, plaintext secrets |
| A03 | Injection | SQL injection, XSS, command injection |
| A04 | Insecure Design | Missing threat modeling |
| A05 | Security Misconfiguration | Default credentials, verbose errors |
| A06 | Vulnerable Components | Outdated dependencies |
| A07 | Authentication Failures | Weak passwords, no MFA |
| A08 | Software Integrity Failures | Untrusted CI/CD, unsigned updates |
| A09 | Logging Failures | No audit trail |
| A10 | SSRF | Server-Side Request Forgery |

---

## SQL Injection Prevention

```python
# ❌ Vulnerable
query = f"SELECT * FROM users WHERE email = '{email}'"

# ✅ Parametrized
cursor.execute("SELECT * FROM users WHERE email = %s", (email,))

# ✅ ORM
User.objects.filter(email=email)
```

---

## XSS Prevention

```python
# ❌ Vulnerable (raw HTML)
return f"<div>{user_input}</div>"

# ✅ Template engine (auto-escape)
# Django/Jinja2 auto-escapes by default
{{ user_input }}

# ✅ React (auto-escapes JSX)
<div>{userInput}</div>
```

---

## Conceptos Relacionados

- [[Django Security]] - Django security
- [[JWT Best Practices]] - JWT
- [[Secrets Management]] - Secrets

---

*"Security is everyone's responsibility."*
