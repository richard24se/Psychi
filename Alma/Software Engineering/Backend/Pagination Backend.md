# Pagination Backend 📄

> Patrones para paginar datos en APIs.

---

## Offset-Based

```python
from fastapi import Query
from pydantic import BaseModel
from typing import List, Generic, TypeVar


T = TypeVar('T')


class PaginatedResponse(BaseModel, Generic[T]):
    items: List[T]
    total: int
    page: int
    page_size: int
    pages: int


@app.get("/users", response_model=PaginatedResponse[User])
async def get_users(
    page: int = Query(1, ge=1),
    page_size: int = Query(10, ge=1, le=100)
):
    offset = (page - 1) * page_size
    
    users = await db.query(User).offset(offset).limit(page_size).all()
    total = await db.query(User).count()
    
    return PaginatedResponse(
        items=users,
        total=total,
        page=page,
        page_size=page_size,
        pages=(total + page_size - 1) // page_size
    )
```

---

## Cursor-Based

```python
from typing import Optional
import base64


class CursorResponse(BaseModel, Generic[T]):
    items: List[T]
    next_cursor: Optional[str]
    has_more: bool


@app.get("/events", response_model=CursorResponse[Event])
async def get_events(
    cursor: Optional[str] = None,
    limit: int = Query(20, le=100)
):
    # Decode cursor
    if cursor:
        last_id = base64.b64decode(cursor).decode()
        query = Event.id > last_id
    else:
        query = True
    
    items = await db.query(Event).filter(query).order_by(Event.id).limit(limit + 1).all()
    
    has_more = len(items) > limit
    if has_more:
        items = items[:-1]
    
    next_cursor = None
    if has_more and items:
        next_cursor = base64.b64encode(items[-1].id.encode()).decode()
    
    return CursorResponse(items=items, next_cursor=next_cursor, has_more=has_more)
```

---

## Comparison

| Offset | Cursor |
|--------|--------|
| Simple | Performant |
| Jump to page | Sequential only |
| Slow on large data | Consistent |

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - FastAPI
- [[PostgreSQL Advanced]] - Queries
- [[API Design]] - Design
- [[Software Engineering]] - Índice

---

*"Page through data efficiently."*
