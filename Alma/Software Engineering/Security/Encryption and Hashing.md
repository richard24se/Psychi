# Encryption and Hashing 🔐

> Criptografía aplicada: hashing, encryption, y key management.

---

## Hashing vs Encryption

| | Hashing | Encryption |
|---|---------|-----------|
| Reversible | ❌ | ✅ |
| Uso | Passwords, integridad | Datos sensibles |
| Ejemplo | bcrypt, SHA-256 | AES-256, RSA |

---

## Password Hashing

```python
import bcrypt

# Hash
password = b"my-secret-password"
salt = bcrypt.gensalt(rounds=12)
hashed = bcrypt.hashpw(password, salt)

# Verify
bcrypt.checkpw(password, hashed)  # True
```

---

## Symmetric Encryption (AES)

```python
from cryptography.fernet import Fernet

key = Fernet.generate_key()
cipher = Fernet(key)

# Encrypt
encrypted = cipher.encrypt(b"sensitive data")

# Decrypt
decrypted = cipher.decrypt(encrypted)
```

---

## Conceptos Relacionados

- [[Secrets Management]] - Secrets
- [[JWT Best Practices]] - JWT signing
- [[Django Security]] - Django crypto

---

*"Hash passwords, encrypt data, never roll your own crypto."*
