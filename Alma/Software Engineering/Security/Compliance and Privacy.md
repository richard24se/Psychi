# Compliance and Privacy 📋

> GDPR, SOC2, HIPAA: compliance para desarrolladores.

---

## GDPR Principios

| Principio | Requisito |
|-----------|-----------|
| **Lawfulness** | Base legal para procesar |
| **Purpose limitation** | Solo para fines declarados |
| **Data minimization** | Solo lo necesario |
| **Accuracy** | Datos correctos y actualizados |
| **Storage limitation** | Retención limitada |
| **Integrity** | Protección adecuada |

---

## Data Subject Rights

```python
# Right to access
@app.get("/api/me/data")
@jwt_required()
def export_my_data():
    user_data = collect_all_user_data(current_user.id)
    return jsonify(user_data)

# Right to deletion
@app.delete("/api/me")
@jwt_required()
def delete_my_account():
    anonymize_user_data(current_user.id)
    delete_user(current_user.id)
    return jsonify({"message": "Account deleted"})
```

---

## SOC 2 Controls

| Area | Controles |
|------|----------|
| Security | Access controls, encryption |
| Availability | Monitoring, DR |
| Confidentiality | Data classification |
| Processing integrity | QA, testing |
| Privacy | GDPR compliance |

---

## Conceptos Relacionados

- [[OWASP Top 10 Security]] - Security
- [[Encryption and Hashing]] - Encryption
- [[Data Governance]] - Data governance

---

*"Privacy by design, not by afterthought."*
