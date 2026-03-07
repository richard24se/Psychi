# Database Comparison Guide 📊

> Guía para elegir la base de datos correcta.

---

## SQL vs NoSQL vs NewSQL

| Tipo | Ejemplos | Mejor Para |
|------|----------|-----------|
| **SQL** | PostgreSQL, MySQL | Transacciones, relaciones |
| **Document** | MongoDB, CouchDB | Flexible schema, JSON |
| **Key-Value** | Redis, DynamoDB | Cache, sessions |
| **Columnar** | Cassandra, HBase | Write-heavy, time series |
| **Graph** | Neo4j, Neptune | Relaciones complejas |
| **Vector** | Pinecone, pgvector | Embeddings, AI search |
| **Time Series** | TimescaleDB, InfluxDB | Metrics, IoT |
| **Search** | Elasticsearch | Full-text search |
| **NewSQL** | CockroachDB, TiDB | Distributed + ACID |

---

## CAP Theorem

| Property | Descripción |
|----------|-------------|
| **C** (Consistency) | Todos ven el mismo dato |
| **A** (Availability) | Siempre responde |
| **P** (Partition tolerance) | Funciona con network splits |

> Solo puedes tener 2 de 3. En sistemas distribuidos, P es obligatorio.

| Sistema | Tipo |
|---------|------|
| PostgreSQL | CP (single node: CA) |
| MongoDB | CP |
| Cassandra | AP |
| DynamoDB | AP (configurable) |

---

## Conceptos Relacionados

- [[PostgreSQL Advanced]] - PostgreSQL
- [[MongoDB Patterns]] - MongoDB
- [[Redis Data Structures]] - Redis
- [[Vector Databases]] - Vector DBs

---

*"There is no best database, only the right one for your use case."*
