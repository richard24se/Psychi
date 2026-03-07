# AWS S3 and Storage 🪣

> Amazon S3: almacenamiento de objetos y patrones de uso.

---

## Python (boto3)

```python
import boto3

s3 = boto3.client('s3')

# Upload
s3.upload_file('local_file.pdf', 'my-bucket', 'uploads/file.pdf')

# Download
s3.download_file('my-bucket', 'uploads/file.pdf', 'local_file.pdf')

# Presigned URL (acceso temporal)
url = s3.generate_presigned_url(
    'get_object',
    Params={'Bucket': 'my-bucket', 'Key': 'private/report.pdf'},
    ExpiresIn=3600,  # 1 hora
)

# List objects
response = s3.list_objects_v2(Bucket='my-bucket', Prefix='uploads/')
for obj in response.get('Contents', []):
    print(obj['Key'], obj['Size'])
```

---

## Storage Classes

| Clase | Acceso | Costo/GB |
|-------|--------|----------|
| Standard | Frecuente | $0.023 |
| Infrequent Access | Mensual | $0.0125 |
| Glacier | Archival | $0.004 |
| Glacier Deep | Raro | $0.00099 |

---

## Lifecycle Rules

```json
{
  "Rules": [{
    "ID": "archive-old",
    "Status": "Enabled",
    "Transitions": [
      {"Days": 30, "StorageClass": "STANDARD_IA"},
      {"Days": 90, "StorageClass": "GLACIER"}
    ],
    "Expiration": {"Days": 365}
  }]
}
```

---

## Conceptos Relacionados

- [[AWS Lambda Functions]] - Lambda triggers
- [[AWS DynamoDB]] - DynamoDB
- [[GCP Cloud Run]] - GCP storage

---

*"S3: the backbone of cloud storage."*
