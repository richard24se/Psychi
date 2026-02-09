# Bulk Operations 📦

> Procesar múltiples registros eficientemente.

---

## Batch Insert

```python
from sqlalchemy.dialects.postgresql import insert


async def bulk_insert_users(users: list[dict]):
    stmt = insert(User).values(users)
    stmt = stmt.on_conflict_do_nothing(index_elements=['email'])
    
    await session.execute(stmt)
    await session.commit()


# Chunks for very large datasets
async def bulk_insert_chunked(data: list, chunk_size: int = 1000):
    for i in range(0, len(data), chunk_size):
        chunk = data[i:i + chunk_size]
        await bulk_insert_users(chunk)
```

---

## Batch API Endpoint

```python
from pydantic import BaseModel
from typing import List


class BulkCreateRequest(BaseModel):
    items: List[CreateItemRequest]


class BulkResult(BaseModel):
    success: int
    failed: int
    errors: List[dict]


@app.post("/items/bulk", response_model=BulkResult)
async def bulk_create(request: BulkCreateRequest):
    success, failed, errors = 0, 0, []
    
    for i, item in enumerate(request.items):
        try:
            await create_item(item)
            success += 1
        except Exception as e:
            failed += 1
            errors.append({"index": i, "error": str(e)})
    
    return BulkResult(success=success, failed=failed, errors=errors)
```

---

## Background Processing

```python
from celery import group


@app.post("/process/bulk")
async def bulk_process(items: List[str]):
    # Crear grupo de tareas
    job = group(process_item.s(item) for item in items)
    result = job.apply_async()
    
    return {"job_id": result.id}


@celery_app.task
def process_item(item_id: str):
    # Procesar individualmente
    pass
```

---

## Conceptos Relacionados

- [[Celery Task Queues]] - Background
- [[PostgreSQL Advanced]] - SQL
- [[Apache Kafka]] - Streaming
- [[Software Engineering]] - Índice

---

*"Process many, efficiently."*
