# AWS IAM 🔐

> Identity and Access Management.

---

## Conceptos

```
┌─────────────────────────────────────────────────────────────────┐
│                         AWS IAM                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  User        │  Role         │  Policy                          │
│  ────        │  ────         │  ──────                          │
│  Human       │  Assumed by   │  Permissions                     │
│  access      │  services     │  JSON document                   │
│                                                                  │
│  Group       │  Instance     │  Boundary                        │
│  ─────       │  Profile      │  ────────                        │
│  User        │  ─────────    │  Max perms                       │
│  collection  │  EC2 roles    │  limit                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Policy Document

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::my-bucket/*"
        },
        {
            "Effect": "Deny",
            "Action": "s3:DeleteObject",
            "Resource": "*"
        }
    ]
}
```

---

## boto3 STS

```python
import boto3


sts = boto3.client('sts')

# Asumir rol
response = sts.assume_role(
    RoleArn='arn:aws:iam::123456789:role/MyRole',
    RoleSessionName='my-session'
)

credentials = response['Credentials']

# Usar credenciales temporales
s3 = boto3.client(
    's3',
    aws_access_key_id=credentials['AccessKeyId'],
    aws_secret_access_key=credentials['SecretAccessKey'],
    aws_session_token=credentials['SessionToken']
)
```

---

## Best Practices

- Least privilege principle
- Usar roles, no access keys
- MFA para usuarios
- Rotar credentials

---

## Conceptos Relacionados

- [[AWS S3]] - Resources
- [[HashiCorp Vault]] - Secrets
- [[RBAC]] - Access control
- [[Software Engineering]] - Índice

---

*"Who can do what on which resources."*
