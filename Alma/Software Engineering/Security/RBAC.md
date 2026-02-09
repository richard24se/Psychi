# RBAC - Role Based Access Control 👥

> Control de acceso basado en roles.

---

## Modelo

```
┌─────────────────────────────────────────────────────────────────┐
│                        RBAC Model                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  User ───has───→ Role ───has───→ Permission                    │
│                                                                  │
│  User: john                                                     │
│    └─ Role: admin                                              │
│         ├─ users:read                                          │
│         ├─ users:write                                         │
│         └─ users:delete                                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Implementación

```python
from enum import Enum
from typing import Set
from fastapi import Depends, HTTPException


class Permission(str, Enum):
    USERS_READ = "users:read"
    USERS_WRITE = "users:write"
    USERS_DELETE = "users:delete"
    ADMIN = "admin:*"


class Role:
    VIEWER = {Permission.USERS_READ}
    EDITOR = {Permission.USERS_READ, Permission.USERS_WRITE}
    ADMIN = {Permission.ADMIN}


def has_permission(required: Permission):
    async def check(current_user = Depends(get_current_user)):
        user_perms = get_user_permissions(current_user)
        
        if Permission.ADMIN in user_perms:
            return current_user
        
        if required not in user_perms:
            raise HTTPException(403, "Permission denied")
        
        return current_user
    
    return check


@app.delete("/users/{id}")
async def delete_user(
    id: str,
    user = Depends(has_permission(Permission.USERS_DELETE))
):
    return await user_service.delete(id)
```

---

## Database Model

```python
# models.py
class Role(Base):
    __tablename__ = "roles"
    
    id = Column(String, primary_key=True)
    name = Column(String, unique=True)
    permissions = Column(ARRAY(String))


class UserRole(Base):
    __tablename__ = "user_roles"
    
    user_id = Column(String, ForeignKey("users.id"))
    role_id = Column(String, ForeignKey("roles.id"))
```

---

## Conceptos Relacionados

- [[OAuth 2.0 Deep Dive]] - OAuth
- [[JWT Best Practices]] - Tokens
- [[ABAC]] - Attribute-based AC
- [[Software Engineering]] - Índice

---

*"Right roles, right access."*
