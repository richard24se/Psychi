# Nginx Configuration ⚙️

> Configuración de Nginx como reverse proxy, load balancer, y static server.

---

## Reverse Proxy

```nginx
upstream backend {
    server app1:8000;
    server app2:8000;
    server app3:8000;
}

server {
    listen 80;
    server_name myapp.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name myapp.com;

    ssl_certificate /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;

    # Security headers
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header Strict-Transport-Security "max-age=31536000" always;

    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /static/ {
        alias /var/www/static/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        proxy_pass http://backend;
    }

    # Gzip
    gzip on;
    gzip_types text/css application/javascript application/json;
    gzip_min_length 1000;
}
```

---

## Load Balancing

```nginx
upstream backend {
    least_conn;                    # Least connections
    server app1:8000 weight=3;    # 3x más tráfico
    server app2:8000;
    server app3:8000 backup;      # Solo si otros fallan
}
```

---

## Conceptos Relacionados

- [[Docker Compose Production]] - Docker
- [[Kubernetes Services and Networking]] - K8s Ingress
- [[Flask Deployment]] - Flask deploy
- [[Django Security]] - Security headers

---

*"Nginx: the Swiss army knife of web infrastructure."*
