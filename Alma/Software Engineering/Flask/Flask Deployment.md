# Flask Deployment 🚀

> Despliegue de aplicaciones Flask en producción.

---

## Gunicorn (Linux/Mac)

```bash
pip install gunicorn

# Básico
gunicorn -w 4 -b 0.0.0.0:8000 "app:create_app()"

# Producción
gunicorn \
    -w 4 \
    -b 0.0.0.0:8000 \
    --timeout 120 \
    --access-logfile - \
    --error-logfile - \
    --preload \
    "app:create_app('production')"
```

---

## Docker

```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000
CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:8000", "app:create_app('production')"]
```

```yaml
# docker-compose.yml
services:
  web:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db/myapp
      - SECRET_KEY=${SECRET_KEY}
    depends_on:
      - db
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: myapp
```

---

## Nginx Reverse Proxy

```nginx
server {
    listen 80;
    server_name myapp.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /static {
        alias /app/static;
        expires 30d;
    }
}
```

---

## Conceptos Relacionados

- [[Flask Application Factory]] - Factory
- [[Docker Multi-Stage Builds]] - Docker
- [[Nginx Configuration]] - Nginx
- [[GCP Cloud Run]] - Cloud deploy

---

*"Never use app.run() in production."*
