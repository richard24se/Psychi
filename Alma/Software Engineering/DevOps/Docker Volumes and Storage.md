# Docker Volumes and Storage 💾

> Persistencia de datos en Docker: volumes, bind mounts, tmpfs.

---

## Tipos

| Tipo | Uso | Comando |
|------|-----|---------|
| Named Volume | Persistent data (DB) | `-v mydata:/data` |
| Bind Mount | Dev (hot reload) | `-v ./src:/app/src` |
| tmpfs | Temp data (secrets) | `--tmpfs /tmp` |

---

## Named Volumes

```bash
docker volume create pgdata
docker run -v pgdata:/var/lib/postgresql/data postgres:16
docker volume ls
docker volume inspect pgdata
```

---

## Docker Compose

```yaml
services:
  db:
    image: postgres:16
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: secret
  
  app:
    build: .
    volumes:
      - ./src:/app/src        # Bind mount (dev)
      - node_modules:/app/node_modules  # Named volume

volumes:
  pgdata:
  node_modules:
```

---

## Backup/Restore

```bash
# Backup
docker run --rm -v pgdata:/data -v $(pwd):/backup alpine \
  tar czf /backup/pgdata.tar.gz /data

# Restore
docker run --rm -v pgdata:/data -v $(pwd):/backup alpine \
  tar xzf /backup/pgdata.tar.gz -C /
```

---

## Conceptos Relacionados

- [[Docker Multi-Stage Builds]] - Docker
- [[Docker Networking]] - Networking
- [[PostgreSQL Advanced]] - PostgreSQL

---

*"Containers are ephemeral, volumes are forever."*
