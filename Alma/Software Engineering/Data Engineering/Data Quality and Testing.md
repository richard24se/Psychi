# Data Quality and Testing 🔍

> Asegurar calidad de datos: validación, testing, y monitoreo.

---

## Great Expectations

```python
import great_expectations as gx

context = gx.get_context()

# Definir expectativas
validator = context.sources.pandas_default.read_csv("data.csv")
validator.expect_column_values_to_not_be_null("email")
validator.expect_column_values_to_be_unique("user_id")
validator.expect_column_values_to_be_between("age", min_value=0, max_value=150)
validator.expect_column_values_to_match_regex("email", r"^[\w]+@[\w]+\.\w+$")

# Validar
results = validator.validate()
print(f"Success: {results.success}")
```

---

## Pandera (Schema Validation)

```python
import pandera as pa
import pandas as pd

schema = pa.DataFrameSchema({
    "user_id": pa.Column(int, pa.Check.gt(0), unique=True),
    "email": pa.Column(str, pa.Check.str_matches(r"^[\w]+@")),
    "age": pa.Column(int, pa.Check.in_range(0, 150), nullable=True),
    "country": pa.Column(str, pa.Check.isin(["US", "PE", "MX", "CO"])),
})

validated_df = schema.validate(df)
```

---

## dbt Tests

```yaml
models:
  - name: orders
    columns:
      - name: order_id
        tests: [unique, not_null]
      - name: amount
        tests:
          - not_null
          - dbt_expectations.expect_column_values_to_be_between:
              min_value: 0
```

---

## Dimensiones de Calidad

| Dimensión | Descripción |
|-----------|-------------|
| **Completeness** | Sin nulls donde no debería |
| **Uniqueness** | Sin duplicados |
| **Accuracy** | Valores correctos |
| **Consistency** | Coherente entre fuentes |
| **Timeliness** | Datos actualizados |
| **Validity** | Formato/tipo correcto |

---

## Conceptos Relacionados

- [[dbt Data Transformation]] - dbt
- [[Data Pipeline Patterns]] - Patterns
- [[Apache Airflow]] - Testing en pipelines

---

*"Bad data in, bad decisions out."*
