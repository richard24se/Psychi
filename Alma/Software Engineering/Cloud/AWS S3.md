# AWS S3 🪣

> Almacenamiento de objetos escalable.

---

## Boto3 Client

```python
import boto3
from botocore.exceptions import ClientError
import logging

logger = logging.getLogger(__name__)

s3 = boto3.client('s3')
```

---

## Operaciones Básicas

```python
# Upload
def upload_file(file_path: str, bucket: str, key: str) -> bool:
    try:
        s3.upload_file(file_path, bucket, key)
        logger.info(f"Uploaded {key} to {bucket}")
        return True
    except ClientError as e:
        logger.error(f"Upload failed: {e}")
        return False


# Download
def download_file(bucket: str, key: str, file_path: str):
    s3.download_file(bucket, key, file_path)


# Upload desde memoria
def upload_bytes(data: bytes, bucket: str, key: str):
    s3.put_object(Bucket=bucket, Key=key, Body=data)


# Listar objetos
def list_objects(bucket: str, prefix: str = ""):
    response = s3.list_objects_v2(Bucket=bucket, Prefix=prefix)
    return [obj['Key'] for obj in response.get('Contents', [])]
```

---

## Presigned URLs

```python
def generate_presigned_url(bucket: str, key: str, expiration: int = 3600) -> str:
    """URL temporal para acceso directo."""
    return s3.generate_presigned_url(
        'get_object',
        Params={'Bucket': bucket, 'Key': key},
        ExpiresIn=expiration
    )


def generate_upload_url(bucket: str, key: str) -> str:
    """URL para upload directo desde cliente."""
    return s3.generate_presigned_url(
        'put_object',
        Params={'Bucket': bucket, 'Key': key},
        ExpiresIn=3600
    )
```

---

## Conceptos Relacionados

- [[AWS Lambda]] - Serverless
- [[File Uploads FastAPI]] - Upload desde API
- [[CDN]] - Distribución
- [[Software Engineering]] - Índice

---

*"Store anything, at any scale."*
