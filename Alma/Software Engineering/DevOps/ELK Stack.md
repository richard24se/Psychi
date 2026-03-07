# ELK Stack 📋

> Elasticsearch, Logstash, Kibana para logging centralizado.

---

## Arquitectura

```
App → Filebeat → Logstash → Elasticsearch → Kibana
```

---

## Docker Compose

```yaml
services:
  elasticsearch:
    image: elasticsearch:8.11.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports: ["9200:9200"]
    volumes:
      - es_data:/usr/share/elasticsearch/data

  logstash:
    image: logstash:8.11.0
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf

  kibana:
    image: kibana:8.11.0
    ports: ["5601:5601"]
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
```

---

## Logstash Config

```ruby
input {
  beats { port => 5044 }
}

filter {
  json { source => "message" }
  date { match => ["timestamp", "ISO8601"] }
  mutate { remove_field => ["host", "agent"] }
}

output {
  elasticsearch {
    hosts => ["elasticsearch:9200"]
    index => "logs-%{+YYYY.MM.dd}"
  }
}
```

---

## Python Structured Logging

```python
import structlog
import logging

structlog.configure(
    processors=[
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer()
    ],
    wrapper_class=structlog.BoundLogger,
)

logger = structlog.get_logger()
logger.info("user_login", user_id=123, ip="192.168.1.1")
# {"event":"user_login","user_id":123,"ip":"192.168.1.1","timestamp":"2025-01-01T..."}
```

---

## Conceptos Relacionados

- [[Prometheus and Grafana]] - Métricas
- [[Docker Compose Production]] - Docker
- [[Nginx Configuration]] - Access logs

---

*"Centralized logging: find issues before users report them."*
