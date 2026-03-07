# n8n Installation 🚀

> Guía de instalación y configuración de n8n usando Docker.

---

## Docker Compose (Producción)

La forma recomendada de correr n8n es con Docker Compose y PostgreSQL.

```yaml
version: '3.8'

services:
  n8n:
    image: n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=${N8N_PASSWORD}
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=${POSTGRES_PASSWORD}
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      - WEBHOOK_URL=https://n8n.tudominio.com/
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      - postgres

  postgres:
    image: postgres:16
    restart: always
    environment:
      - POSTGRES_USER=n8n
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=n8n
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  n8n_data:
  postgres_data:
```

---

## Variables de Entorno Clave

| Variable | Descripción | Importancia |
|----------|-------------|-------------|
| `N8N_ENCRYPTION_KEY` | Clave para encriptar credenciales | **CRÍTICA**. Si la pierdes, no puedes recuperar credenciales. |
| `WEBHOOK_URL` | URL pública de tu instancia | Necesaria para que los Webhooks triggers funcionen correctamente. |
| `DB_TYPE` | Tipo de base de datos | Usa `postgresdb` en producción. `sqlite` es solo para pruebas. |
| `N8N_USER_MANAGEMENT_DISABLED` | Desactiva gestión de usuarios | Default `false`. Pon `true` si eres el único usuario. |
| `EXECUTIONS_DATA_PRUNE` | Borra histortial antiguo | `true` para evitar llenar el disco. |
| `EXECUTIONS_DATA_MAX_AGE` | Horas para guardar historial | Ej: `168` (1 semana). |

---

## Métodos Alternativos

### Docker CLI (Rápido)

```bash
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

### npm (Local Dev)

```bash
npm install n8n -g
n8n start
```

---

## Conceptos Relacionados

- [[n8n Architecture]] - Por qué usar Postgres
- [[n8n Deployment]] - Configuración con Nginx y SSL
- [[n8n Security]] - Asegurando tu instancia
