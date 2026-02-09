# Documentation as Code 📚

> Documentación versionada junto al código.

---

## MkDocs

```bash
pip install mkdocs mkdocs-material
```

```yaml
# mkdocs.yml
site_name: My API Docs
theme:
  name: material
  palette:
    scheme: slate
    primary: indigo

nav:
  - Home: index.md
  - Getting Started: getting-started.md
  - API Reference: api/

plugins:
  - search
  - mkdocstrings:
      handlers:
        python:
          selection:
            docstring_style: google
```

---

## Docstrings

```python
def create_user(name: str, email: str) -> User:
    """Create a new user.
    
    Args:
        name: The user's full name.
        email: The user's email address.
    
    Returns:
        The created User object.
    
    Raises:
        ValueError: If email is invalid.
        DuplicateError: If user already exists.
    
    Example:
        >>> user = create_user("John", "john@example.com")
        >>> print(user.id)
        '123'
    """
```

---

## OpenAPI/FastAPI

```python
from fastapi import FastAPI


app = FastAPI(
    title="My API",
    description="API for managing users",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc"
)


@app.get("/users/{id}", summary="Get user by ID")
async def get_user(id: str):
    """
    Retrieve a user by their unique identifier.
    
    - **id**: The unique user ID
    """
```

---

## ADRs

```markdown
# ADR-001: Use PostgreSQL

## Status
Accepted

## Context
We need a database for our application.

## Decision
We will use PostgreSQL.

## Consequences
- Good: ACID, JSON support
- Bad: More complex than SQLite
```

---

## Conceptos Relacionados

- [[API Versioning]] - API docs
- [[Code Review Best Practices]] - Quality
- [[OpenAPI Generation]] - Auto docs
- [[Software Engineering]] - Índice

---

*"If it's not documented, it doesn't exist."*
