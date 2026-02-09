# Database Indexing 📇

> Optimizar consultas con índices.

---

## Tipos de Índices

```
┌─────────────────────────────────────────────────────────────────┐
│                       Index Types                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  B-Tree (default)  │  Hash          │  GIN/GiST               │
│  ─────────────────  │  ────          │  ───────                │
│  Range queries     │  Equality only │  Full-text, JSONB       │
│  ORDER BY          │  Fast lookup   │  Arrays                 │
│  <, >, BETWEEN     │  No range      │  Geospatial             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## PostgreSQL

```sql
-- B-Tree (default)
CREATE INDEX idx_users_email ON users(email);

-- Partial index
CREATE INDEX idx_active_users ON users(email) WHERE active = true;

-- Composite index
CREATE INDEX idx_user_created ON users(user_id, created_at);

-- GIN para JSONB
CREATE INDEX idx_data_gin ON documents USING GIN(data);

-- Full-text search
CREATE INDEX idx_search ON articles USING GIN(to_tsvector('english', content));

-- Unique
CREATE UNIQUE INDEX idx_unique_email ON users(email);
```

---

## Explain Analyze

```sql
EXPLAIN ANALYZE
SELECT * FROM users WHERE email = 'john@example.com';

-- Output:
-- Index Scan using idx_users_email on users  (cost=0.42..8.44 rows=1 width=40)
-- Index Cond: (email = 'john@example.com')
-- Actual Time: 0.019ms
```

---

## Cuándo Indexar

| ✅ Indexar | ❌ No indexar |
|----------|--------------|
| WHERE frecuente | Tablas pequeñas |
| JOIN columns | Columnas con muchos NULL |
| ORDER BY | Writes muy frecuentes |
| UNIQUE constraint | Low cardinality |

---

## Conceptos Relacionados

- [[PostgreSQL Advanced]] - PostgreSQL
- [[Query Optimization]] - Performance
- [[SQLAlchemy Async]] - ORM
- [[Software Engineering]] - Índice

---

*"The right index for the right query."*
