# PostgreSQL Advanced 🐘

> Optimización y features avanzados de PostgreSQL.

---

## Índices

```sql
-- indexes.sql
-- B-tree (default, igualdad y rangos)
CREATE INDEX idx_users_email ON users(email);

-- Hash (solo igualdad exacta)
CREATE INDEX idx_users_id_hash ON users USING hash(id);

-- GIN (arrays, JSONB, full-text)
CREATE INDEX idx_posts_tags ON posts USING gin(tags);
CREATE INDEX idx_docs_content ON documents USING gin(to_tsvector('spanish', content));

-- Partial (condicional)
CREATE INDEX idx_active_users ON users(email) WHERE active = true;

-- Expresión
CREATE INDEX idx_users_lower_email ON users(lower(email));

-- Multicolumn
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at DESC);
```

---

## JSONB

```sql
-- jsonb_operations.sql
-- Crear tabla con JSONB
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    data JSONB
);

-- Insertar
INSERT INTO products (name, data) VALUES 
('Laptop', '{"price": 1200, "specs": {"ram": 16, "ssd": 512}}');

-- Queries
SELECT * FROM products WHERE data->>'price' = '1200';
SELECT * FROM products WHERE data->'specs'->>'ram' = '16';
SELECT * FROM products WHERE data @> '{"price": 1200}';

-- Update parcial
UPDATE products 
SET data = jsonb_set(data, '{specs,ram}', '32')
WHERE id = 1;

-- Agregar campo
UPDATE products 
SET data = data || '{"stock": 100}'
WHERE id = 1;
```

---

## CTEs y Window Functions

```python
# advanced_queries.py
"""Queries avanzadas con SQLAlchemy."""
from sqlalchemy import text


# CTE recursiva
cte_query = """
WITH RECURSIVE subordinates AS (
    SELECT id, name, manager_id, 1 as level
    FROM employees
    WHERE id = :root_id
    
    UNION ALL
    
    SELECT e.id, e.name, e.manager_id, s.level + 1
    FROM employees e
    INNER JOIN subordinates s ON e.manager_id = s.id
)
SELECT * FROM subordinates;
"""


# Window functions
window_query = """
SELECT 
    id,
    name,
    department,
    salary,
    AVG(salary) OVER (PARTITION BY department) as dept_avg,
    salary - AVG(salary) OVER (PARTITION BY department) as diff_from_avg,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) as rank
FROM employees;
"""


# Ejecutar
async with session.begin():
    result = await session.execute(text(cte_query), {"root_id": 1})
    employees = result.fetchall()
```

---

## Particionamiento

```sql
-- partitioning.sql
-- Tabla particionada por rango
CREATE TABLE orders (
    id SERIAL,
    user_id INT,
    amount DECIMAL,
    created_at TIMESTAMP
) PARTITION BY RANGE (created_at);

-- Crear particiones
CREATE TABLE orders_2024_q1 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');

CREATE TABLE orders_2024_q2 PARTITION OF orders
    FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');

-- Índices en particiones
CREATE INDEX idx_orders_user ON orders(user_id);
```

---

## Performance Tips

```sql
-- Analizar query
EXPLAIN ANALYZE 
SELECT * FROM users WHERE email = 'test@example.com';

-- Estadísticas
ANALYZE users;

-- Configuración
SET work_mem = '256MB';
SET maintenance_work_mem = '512MB';

-- Connection pooling (pgbouncer config)
-- pool_mode = transaction
-- max_client_conn = 1000
-- default_pool_size = 25
```

---

## Conceptos Relacionados

- [[SQLAlchemy Async]] - ORM con PostgreSQL
- [[Database Indexing]] - Estrategias de índices
- [[Query Optimization]] - Optimización
- [[Software Engineering]] - Índice principal

---

*"PostgreSQL: The world's most advanced open source database."*
