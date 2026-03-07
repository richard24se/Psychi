# REST API Design Best Practices 📐

> Diseño de APIs REST: convenciones, versionamiento, HATEOAS.

---

## URL Design

```
✅ GET    /api/v1/users              # List
✅ GET    /api/v1/users/123          # Get one
✅ POST   /api/v1/users              # Create
✅ PUT    /api/v1/users/123          # Full update
✅ PATCH  /api/v1/users/123          # Partial update
✅ DELETE /api/v1/users/123          # Delete
✅ GET    /api/v1/users/123/orders   # Nested resource

❌ GET    /api/getUsers
❌ POST   /api/deleteUser
❌ GET    /api/user_list
```

---

## Response Codes

| Code | Significado | Cuándo |
|------|------------|--------|
| 200 | OK | GET, PUT success |
| 201 | Created | POST success |
| 204 | No Content | DELETE success |
| 400 | Bad Request | Validation error |
| 401 | Unauthorized | Missing auth |
| 403 | Forbidden | No permission |
| 404 | Not Found | Resource missing |
| 409 | Conflict | Duplicate |
| 422 | Unprocessable | Business rule violation |
| 429 | Too Many Requests | Rate limited |
| 500 | Server Error | Bug |

---

## Pagination

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total": 150,
    "total_pages": 8,
    "next": "/api/v1/users?page=2"
  }
}
```

---

## Conceptos Relacionados

- [[Django REST Framework]] - DRF
- [[Flask RESTful APIs]] - Flask
- [[API Security]] - Security
- [[GraphQL Fundamentals]] - GraphQL

---

*"A well-designed API is a joy to use."*
