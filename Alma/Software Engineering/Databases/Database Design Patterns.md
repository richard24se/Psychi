# Database Design Patterns 📐

> Patrones de diseño para bases de datos relacionales.

---

## Normalization

| Forma Normal | Regla |
|-------------|-------|
| **1NF** | Valores atómicos, no arrays |
| **2NF** | 1NF + sin dependencias parciales |
| **3NF** | 2NF + sin dependencias transitivas |
| **BCNF** | 3NF + toda dependencia es key |

---

## Soft Delete

```sql
ALTER TABLE users ADD COLUMN deleted_at TIMESTAMP NULL;
ALTER TABLE users ADD COLUMN is_deleted BOOLEAN DEFAULT FALSE;

-- Query (excluir borrados)
SELECT * FROM users WHERE is_deleted = FALSE;

-- "Borrar"
UPDATE users SET is_deleted = TRUE, deleted_at = NOW() WHERE id = 123;
```

---

## Audit Trail

```sql
CREATE TABLE audit_log (
    id SERIAL PRIMARY KEY,
    table_name VARCHAR(100),
    record_id INTEGER,
    action VARCHAR(10),  -- INSERT, UPDATE, DELETE
    old_data JSONB,
    new_data JSONB,
    changed_by INTEGER REFERENCES users(id),
    changed_at TIMESTAMP DEFAULT NOW()
);

-- Trigger
CREATE OR REPLACE FUNCTION audit_trigger()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO audit_log (table_name, record_id, action, old_data, new_data)
    VALUES (TG_TABLE_NAME, COALESCE(NEW.id, OLD.id), TG_OP, 
            row_to_json(OLD), row_to_json(NEW));
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## Multi-Tenancy

| Estrategia | Aislamiento | Complejidad | Costo |
|-----------|-------------|-------------|-------|
| **Shared DB + Column** | Bajo | Baja | Bajo |
| **Schema per tenant** | Medio | Media | Medio |
| **DB per tenant** | Alto | Alta | Alto |

---

## Conceptos Relacionados

- [[PostgreSQL Advanced]] - PostgreSQL
- [[SQL Query Optimization]] - Optimization
- [[Data Modeling Dimensional]] - Dimensional

---

*"Good schema design prevents bad queries."*
