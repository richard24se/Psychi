# File Uploads FastAPI 📁

> Manejo de archivos en APIs.

---

## Upload Simple

```python
from fastapi import FastAPI, UploadFile, File
import shutil
from pathlib import Path


UPLOAD_DIR = Path("uploads")
UPLOAD_DIR.mkdir(exist_ok=True)


@app.post("/upload")
async def upload_file(file: UploadFile = File(...)):
    file_path = UPLOAD_DIR / file.filename
    
    with file_path.open("wb") as buffer:
        shutil.copyfileobj(file.file, buffer)
    
    return {
        "filename": file.filename,
        "size": file_path.stat().st_size
    }
```

---

## Múltiples Archivos

```python
from typing import List


@app.post("/upload-multiple")
async def upload_multiple(files: List[UploadFile] = File(...)):
    results = []
    for file in files:
        # Process each file
        content = await file.read()
        results.append({
            "filename": file.filename,
            "size": len(content)
        })
    return results
```

---

## Validación

```python
ALLOWED_TYPES = ["image/jpeg", "image/png", "application/pdf"]
MAX_SIZE = 10 * 1024 * 1024  # 10MB


@app.post("/upload-validated")
async def upload_validated(file: UploadFile = File(...)):
    # Validate type
    if file.content_type not in ALLOWED_TYPES:
        raise HTTPException(400, "File type not allowed")
    
    # Read and validate size
    content = await file.read()
    if len(content) > MAX_SIZE:
        raise HTTPException(400, "File too large")
    
    # Reset for reuse
    await file.seek(0)
    
    return {"status": "valid"}
```

---

## Upload a S3

```python
import boto3


s3 = boto3.client("s3")


@app.post("/upload-s3")
async def upload_to_s3(file: UploadFile = File(...)):
    s3.upload_fileobj(
        file.file,
        "my-bucket",
        f"uploads/{file.filename}"
    )
    return {"url": f"s3://my-bucket/uploads/{file.filename}"}
```

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - FastAPI
- [[AWS S3]] - Storage
- [[Form Handling]] - Forms
- [[Software Engineering]] - Índice

---

*"Handle files with care."*
