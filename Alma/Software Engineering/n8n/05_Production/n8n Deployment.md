# n8n Deployment 🚀

> Cómo llevar n8n a producción de forma segura y escalable.

---

## Arquitectura de Producción

No expongas n8n directamente (puerto 5678) a internet. Usa un **Reverse Proxy**.

```mermaid
graph TD
    Internet -->|HTTPS 443| Nginx[Nginx / Traefik]
    Nginx -->|HTTP 5678| n8n[n8n Container]
    n8n --> DB[(PostgreSQL)]
```

### Configuración Nginx

```nginx
server {
    listen 443 ssl http2;
    server_name n8n.tuempresa.com;

    # SSL Config (Let's Encrypt)...

    location / {
        proxy_pass http://localhost:5678;
        proxy_set_header Connection '';
        proxy_http_version 1.1;
        chunked_transfer_encoding off;
        proxy_buffering off;
        proxy_cache off;
    }
    
    # WebSocket support for realtime updates
    location /webhook/ {
        proxy_pass http://localhost:5678;
        # ...headers...
    }
}
```

---

## Escalamiento (Queue Mode)

Cuando un solo servidor no basta.

1. **Main:** Solo maneja webhooks y UI.
2. **Workers:** Procesan los workflows.
3. **Redis:** Comunica Main con Workers.

**Docker Compose changes:**
- Agregar servicio `redis`.
- Agregar servicio `n8n-worker` (misma imagen, comando `n8n worker`).
- Variables: `EXECUTIONS_MODE=queue`, `QUEUE_BULL_REDIS_HOST=redis`.

---

## Backups

Qué respaldar:
1. **Database:** Dump diario de PostgreSQL. Contiene workflows y credenciales.
2. **Encryption Key:** Guárdala en un gestor de secretos (1Password, Vault).
3. **User Files:** Si usas el nodo `Write File` a un volumen persistente.

---

## Conceptos Relacionados

- [[n8n Installation]] - Docker setup básico
- [[n8n Security]] - Seguridad adicional
- [[n8n Monitoring]] - Monitoreo
