# SQL Query Optimization 🚀

> Optimización de queries SQL para máximo rendimiento.

---

## EXPLAIN ANALYZE

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT u.name, COUNT(o.id) as total_orders
FROM users u
JOIN orders o ON u.id = o.user_id
WHERE o.created_at >= '2025-01-01'
GROUP BY u.name
ORDER BY total_orders DESC
LIMIT 10;
```

---

## Problemas Comunes

| Problema | Solución |
|---------|----------|
| Seq Scan en tabla grande | Crear índice |
| N+1 queries | JOINs o batch loading |
| SELECT * | Solo columnas necesarias |
| No index en WHERE | Agregar índice |
| OR en WHERE | UNION ALL |
| LIKE '%text%' | Full-text search / GIN |
| Sort sin índice | Índice con ORDER BY |

---

## Anti-Patterns

```sql
-- ❌ Función en columna (no usa índice)
SELECT * FROM users WHERE LOWER(email) = 'test@example.com';
-- ✅ Expression index
CREATE INDEX idx_lower_email ON users(LOWER(email));

-- ❌ SELECT * con JOIN
SELECT * FROM orders JOIN users ON orders.user_id = users.id;
-- ✅ Solo columnas necesarias
SELECT o.id, o.amount, u.name FROM orders o JOIN users u ON o.user_id = u.id;
```

---

## Checklist

- [ ] EXPLAIN ANALYZE antes de producción
- [ ] Índices en columnas de WHERE, JOIN, ORDER BY
- [ ] Evitar SELECT *
- [ ] Paginar con LIMIT/OFFSET o cursor
- [ ] Usar CTEs para legibilidad
- [ ] Monitorear slow queries

---

## Conceptos Relacionados

- [[PostgreSQL Advanced]] - PostgreSQL
- [[Django QuerySet Optimization]] - Django ORM
- [[GCP BigQuery]] - BigQuery SQL

---

*"The fastest query is the one you don't execute."*
