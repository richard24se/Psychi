# Cloud IAM and Security 🔐

> Identity and Access Management en Cloud providers.

---

## AWS IAM

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::my-bucket/*",
    "Condition": {
      "IpAddress": {"aws:SourceIp": "10.0.0.0/8"}
    }
  }]
}
```

---

## GCP IAM

```bash
# Asignar rol
gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:myapp@my-project.iam.gserviceaccount.com" \
  --role="roles/cloudsql.client"

# Service account
gcloud iam service-accounts create myapp \
  --display-name="My App Service Account"
```

---

## Principio de Least Privilege

| ✅ Hacer | ❌ No hacer |
|---------|-----------|
| Roles específicos por servicio | Admin/root compartido |
| Service accounts por app | User credentials en apps |
| Rotar credenciales | Credenciales estáticas |
| Audit logging | Sin monitoreo |

---

## Conceptos Relacionados

- [[Secrets Management]] - Secrets
- [[AWS Lambda Functions]] - IAM para Lambda
- [[Kubernetes Deployments]] - RBAC K8s

---

*"Least privilege: the foundation of cloud security."*
