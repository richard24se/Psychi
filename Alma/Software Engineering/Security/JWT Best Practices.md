# JWT Best Practices 🔑

> JSON Web Tokens: implementación segura y patrones.

---

## Estructura

```
Header.Payload.Signature
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjMifQ.signature
```

---

## Best Practices

| ✅ Hacer | ❌ No hacer |
|---------|-----------|
| Usar RS256 (asymmetric) | HS256 con secret débil |
| Tokens cortos (15min) | Tokens de 30 días |
| Refresh tokens (httpOnly) | Token en localStorage |
| Validar issuer, audience | Confiar sin validar |

---

## Refresh Token Flow

```python
access_token = create_access_token(user_id, expires=timedelta(minutes=15))
refresh_token = create_refresh_token(user_id, expires=timedelta(days=7))
```

---

## Conceptos Relacionados

- [[Flask Authentication]] - Flask JWT
- [[OWASP Top 10 Security]] - OWASP
- [[Django Security]] - Django auth

---

*"JWTs are not sessions. Treat them differently."*
