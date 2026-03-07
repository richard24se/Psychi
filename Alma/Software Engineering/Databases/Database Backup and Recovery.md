# Database Backup and Recovery 💾

> Estrategias de backup y disaster recovery para bases de datos.

---

## PostgreSQL Backups

```bash
# Logical backup
pg_dump -h localhost -U user mydb > backup.sql
pg_dump -h localhost -U user -Fc mydb > backup.dump  # Custom format

# Restore
psql -h localhost -U user mydb < backup.sql
pg_restore -h localhost -U user -d mydb backup.dump

# Base backup (physical)
pg_basebackup -h localhost -U replicator -D /backups/base -Ft -z

# WAL archiving (Point-in-Time Recovery)
archive_command = 'cp %p /backups/wal/%f'
```

---

## Estrategia 3-2-1

| Regla | Descripción |
|-------|-------------|
| **3** copias | Original + 2 backups |
| **2** medios | Diferentes storage types |
| **1** offsite | Al menos 1 en otra ubicación |

---

## RPO vs RTO

| Métrica | Significado | Ejemplo |
|---------|------------|---------|
| **RPO** | Recovery Point Objective | Máx 1h de data loss |
| **RTO** | Recovery Time Objective | Restaurar en < 30min |

---

## Conceptos Relacionados

- [[PostgreSQL Replication]] - Replication
- [[PostgreSQL Advanced]] - PostgreSQL
- [[Secrets Management]] - Backup encryption

---

*"The best time to test your backup is before you need it."*
