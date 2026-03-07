# AWS SQS and SNS 📬

> Messaging services: SQS (queues) y SNS (pub/sub).

---

## SQS (Simple Queue Service)

```python
import boto3
import json

sqs = boto3.client('sqs')
queue_url = 'https://sqs.us-east-1.amazonaws.com/123456/myqueue'

# Send message
sqs.send_message(QueueUrl=queue_url, MessageBody=json.dumps({'order_id': 123}))

# Receive messages
response = sqs.receive_message(QueueUrl=queue_url, MaxNumberOfMessages=10, WaitTimeSeconds=20)
for msg in response.get('Messages', []):
    data = json.loads(msg['Body'])
    process(data)
    sqs.delete_message(QueueUrl=queue_url, ReceiptHandle=msg['ReceiptHandle'])
```

---

## SNS (Simple Notification Service)

```python
sns = boto3.client('sns')
topic_arn = 'arn:aws:sns:us-east-1:123456:notifications'

# Publish
sns.publish(TopicArn=topic_arn, Message=json.dumps({'event': 'order_created'}))

# Subscribe
sns.subscribe(TopicArn=topic_arn, Protocol='sqs', Endpoint=queue_arn)
```

---

## SQS vs SNS vs Pub/Sub

| Feature | SQS | SNS | GCP Pub/Sub |
|---------|-----|-----|-------------|
| Pattern | Queue | Pub/Sub | Pub/Sub |
| Consumers | 1 (o FIFO) | Multiple | Multiple |
| Retention | 14 days | No retention | 31 days |

---

## Conceptos Relacionados

- [[AWS Lambda Functions]] - Lambda triggers
- [[GCP Pub Sub]] - GCP alternativa
- [[Apache Kafka Fundamentals]] - Kafka

---

*"SQS for queuing, SNS for broadcasting."*
