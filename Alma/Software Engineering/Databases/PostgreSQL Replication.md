# PostgreSQL Replication 🔄

> Replicación y alta disponibilidad en PostgreSQL.

---

## Streaming Replication

```bash
# postgresql.conf (primary)
wal_level = replica
max_wal_senders = 10
synchronous_commit = on

# pg_hba.conf
host replication replicator 10.0.0.0/24 md5

# Setup replica
pg_basebackup -h primary -U replicator -D /var/lib/postgresql/data -R
```

---

## Tipos de Réplica

| Tipo | Latencia | Consistencia | Uso |
|------|----------|-------------|-----|
| **Sync** | Mayor | Fuerte | Failover |
| **Async** | Menor | Eventual | Read replicas |
| **Logical** | Variable | Eventual | Selective replication |

---

## Patroni (HA)

```yaml
# patroni.yml
scope: mycluster
namespace: /db/
name: node1
restapi:
  listen: 0.0.0.0:8008
postgresql:
  listen: 0.0.0.0:5432
  data_dir: /var/lib/postgresql/data
  parameters:
    max_connections: 200
    shared_buffers: 2GB
```

---

## Conceptos Relacionados

- [[PostgreSQL Advanced]] - PostgreSQL
- [[SQL Query Optimization]] - Query optimization
- [[Kubernetes Deployments]] - K8s databases

---

*"Replication: your database's insurance policy."*
