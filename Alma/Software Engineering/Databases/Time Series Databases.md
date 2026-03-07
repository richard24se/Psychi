# Time Series Databases ⏰

> Bases de datos optimizadas para datos temporales.

---

## TimescaleDB (PostgreSQL extension)

```sql
-- Hypertable
CREATE TABLE metrics (
    time TIMESTAMPTZ NOT NULL,
    device_id TEXT,
    temperature DOUBLE PRECISION,
    humidity DOUBLE PRECISION
);
SELECT create_hypertable('metrics', 'time');

-- Continuous aggregate
CREATE MATERIALIZED VIEW metrics_hourly
WITH (timescaledb.continuous) AS
SELECT 
    time_bucket('1 hour', time) AS bucket,
    device_id,
    AVG(temperature) AS avg_temp,
    MAX(temperature) AS max_temp
FROM metrics
GROUP BY bucket, device_id;

-- Retention policy
SELECT add_retention_policy('metrics', INTERVAL '90 days');
```

---

## InfluxDB

```python
from influxdb_client import InfluxDBClient, Point

client = InfluxDBClient(url="http://localhost:8086", token="my-token")
write_api = client.write_api()

point = Point("temperature") \
    .tag("location", "office") \
    .field("value", 23.5)

write_api.write(bucket="mydb", record=point)
```

---

## Conceptos Relacionados

- [[PostgreSQL Advanced]] - PostgreSQL
- [[Prometheus and Grafana]] - Monitoring
- [[Apache Kafka Fundamentals]] - Streaming

---

*"Time series: purpose-built for temporal data."*
