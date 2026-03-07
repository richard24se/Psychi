# Graph Databases (Neo4j) 🕸️

> Bases de datos de grafos para relaciones complejas.

---

## Cypher Query Language

```cypher
// Create
CREATE (u:User {name: 'Richard', email: 'r@example.com'})
CREATE (p:Product {name: 'Python Book', price: 29.99})
CREATE (u)-[:PURCHASED {date: '2025-01-01'}]->(p)

// Query
MATCH (u:User)-[:PURCHASED]->(p:Product)
WHERE u.name = 'Richard'
RETURN p.name, p.price

// Recommendations (friends of friends who bought)
MATCH (u:User {name: 'Richard'})-[:FRIENDS_WITH]->(friend)-[:PURCHASED]->(p:Product)
WHERE NOT (u)-[:PURCHASED]->(p)
RETURN p.name, COUNT(friend) AS recommendations
ORDER BY recommendations DESC
LIMIT 5
```

---

## Use Cases

| Caso | Ejemplo |
|------|---------|
| Social networks | Friends, followers |
| Recommendations | Collaborative filtering |
| Fraud detection | Transaction graphs |
| Knowledge graphs | Entity relationships |
| Network topology | Infrastructure mapping |

---

## Conceptos Relacionados

- [[PostgreSQL Advanced]] - SQL
- [[MongoDB Patterns]] - MongoDB
- [[Redis Data Structures]] - Redis

---

*"When relationships ARE the data, use a graph."*
