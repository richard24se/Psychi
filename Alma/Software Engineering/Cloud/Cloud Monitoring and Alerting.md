# Cloud Monitoring and Alerting 📈

> Monitoreo cloud-native con CloudWatch, Cloud Monitoring, y Azure Monitor.

---

## AWS CloudWatch

```python
import boto3

cloudwatch = boto3.client('cloudwatch')

# Custom metric
cloudwatch.put_metric_data(
    Namespace='MyApp',
    MetricData=[{
        'MetricName': 'OrdersProcessed',
        'Value': 42,
        'Unit': 'Count',
    }]
)

# Alarm
cloudwatch.put_metric_alarm(
    AlarmName='HighErrorRate',
    MetricName='5XXError',
    Namespace='AWS/ApiGateway',
    StatisticType='Statistic',
    Statistic='Sum',
    Period=300,
    EvaluationPeriods=2,
    Threshold=10,
    ComparisonOperator='GreaterThanThreshold',
    AlarmActions=['arn:aws:sns:us-east-1:123456:alerts'],
)
```

---

## GCP Cloud Monitoring

```bash
# Alerting policy
gcloud alpha monitoring policies create \
  --notification-channels="projects/myproject/notificationChannels/123" \
  --display-name="High Latency" \
  --condition-display-name="P99 > 500ms"
```

---

## Key Metrics

| Categoría | Métricas |
|-----------|---------|
| **Availability** | Uptime, error rate, health checks |
| **Performance** | Latency P50/P95/P99, throughput |
| **Resources** | CPU, memory, disk, network |
| **Business** | Orders/min, revenue, user signups |

---

## Conceptos Relacionados

- [[Prometheus and Grafana]] - Self-hosted monitoring
- [[ELK Stack]] - Logging
- [[Cloud Architecture Patterns]] - Patterns

---

*"Monitor everything, alert on what matters."*
