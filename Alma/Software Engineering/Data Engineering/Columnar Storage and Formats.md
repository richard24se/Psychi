# Columnar Storage and Formats 📊

> Formatos columnares para analytics de alto rendimiento.

---

## Row vs Columnar

```
Row Storage:        Columnar Storage:
┌──┬──┬──┬──┐      ┌──┬──┬──┬──┐
│id│nm│ag│ct│      │id│id│id│id│ → Column 1
├──┼──┼──┼──┤      ├──┼──┼──┼──┤
│ 1│Jo│25│US│      │nm│nm│nm│nm│ → Column 2
├──┼──┼──┼──┤      ├──┼──┼──┼──┤
│ 2│Li│30│PE│      │ag│ag│ag│ag│ → Column 3
└──┴──┴──┴──┘      └──┴──┴──┴──┘
```

---

## Parquet

```python
import pyarrow as pa
import pyarrow.parquet as pq

# Write
table = pa.Table.from_pandas(df)
pq.write_table(table, 'data.parquet', compression='snappy')

# Read (column pruning)
table = pq.read_table('data.parquet', columns=['name', 'amount'])

# Partitioned write
pq.write_to_dataset(table, 'output/', partition_cols=['year', 'month'])
```

---

## Comparación

| Formato | Tipo | Compression | Schema | Best For |
|---------|------|-------------|--------|----------|
| Parquet | Columnar | Snappy/Gzip | ✅ | Analytics |
| ORC | Columnar | Zlib/Snappy | ✅ | Hive/Hadoop |
| Avro | Row | Deflate | ✅ | Streaming |
| CSV | Row | None | ❌ | Exchange |
| JSON | Row | None | Flexible | APIs |

---

## Conceptos Relacionados

- [[Apache Spark Fundamentals]] - Spark + Parquet
- [[Data Lake Architecture]] - Storage formats
- [[GCP BigQuery]] - Columnar warehouse

---

*"Columnar: read only what you need."*
