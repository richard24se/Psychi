# PostgreSQL Advanced 🐘

> PostgreSQL avanzado: performance, indexing, y features avanzados.

---

## Índices

```sql
-- B-Tree (default)
CREATE INDEX idx_users_email ON users(email);

-- Partial index
CREATE INDEX idx_active_users ON users(email) WHERE active = true;

-- Composite index
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at DESC);

-- GIN (Full-text search, JSONB)
CREATE INDEX idx_products_tags ON products USING GIN(tags);

-- GiST (Geospatial)
CREATE INDEX idx_locations ON stores USING GIST(location);

-- BRIN (Large sequential data)
CREATE INDEX idx_logs_time ON logs USING BRIN(created_at);
```

---

## JSONB

```sql
-- Store JSON
CREATE TABLE events (
    id SERIAL PRIMARY KEY,
    data JSONB NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Query JSONB
SELECT data->>'name' AS name, data->'address'->>'city' AS city
FROM events
WHERE data @> '{"type": "purchase"}';

-- Index JSONB
CREATE INDEX idx_events_type ON events USING GIN(data);
```

---

## CTEs y Window Functions

```sql
WITH monthly_revenue AS (
    SELECT
        DATE_TRUNC('month', created_at) AS month,
        SUM(amount) AS revenue
    FROM orders
    GROUP BY 1
)
SELECT
    month,
    revenue,
    LAG(revenue) OVER (ORDER BY month) AS prev_month,
    revenue - LAG(revenue) OVER (ORDER BY month) AS growth
FROM monthly_revenue;
```

---

## Partitioning

```sql
CREATE TABLE orders (
    id SERIAL,
    created_at TIMESTAMP,
    amount DECIMAL
) PARTITION BY RANGE (created_at);

CREATE TABLE orders_2025_q1 PARTITION OF orders
    FOR VALUES FROM ('2025-01-01') TO ('2025-04-01');
```

---

## Conceptos Relacionados

- [[SQL Query Optimization]] - Optimization
- [[PostgreSQL Replication]] - Replication
- [[Django ORM Deep Dive]] - Django ORM

---

*"PostgreSQL: the world's most advanced open source database."*
