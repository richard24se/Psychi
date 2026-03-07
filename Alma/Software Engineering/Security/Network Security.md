# Network Security 🌐

> Seguridad de red: firewalls, TLS, VPN, zero trust.

---

## TLS/SSL

```bash
# Generar certificado (Let's Encrypt)
certbot certonly --nginx -d myapp.com

# Verificar
openssl s_client -connect myapp.com:443
openssl x509 -in cert.pem -text -noout
```

---

## Firewall Rules

```bash
# UFW (Ubuntu)
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp    # SSH
ufw allow 80/tcp    # HTTP
ufw allow 443/tcp   # HTTPS
ufw enable
```

---

## Zero Trust

| Principio | Descripción |
|-----------|-------------|
| Verify explicitly | Autenticar siempre |
| Least privilege | Mínimo acceso |
| Assume breach | Asumir compromiso |

---

## Conceptos Relacionados

- [[OWASP Top 10 Security]] - OWASP
- [[Cloud IAM and Security]] - Cloud IAM
- [[Nginx Configuration]] - TLS termination

---

*"Trust nothing, verify everything."*
