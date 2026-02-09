# AWS SQS 📬

> Simple Queue Service para mensajería.

---

## Setup

```bash
pip install boto3
```

```python
import boto3
import json


sqs = boto3.client('sqs')
queue_url = "https://sqs.us-east-1.amazonaws.com/123456789/my-queue"
```

---

## Enviar Mensajes

```python
# Mensaje simple
response = sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=json.dumps({"user_id": "123", "action": "process"})
)

# Con atributos
response = sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=json.dumps(data),
    MessageAttributes={
        'Type': {
            'DataType': 'String',
            'StringValue': 'order'
        }
    }
)
```

---

## Recibir Mensajes

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20  # Long polling
)

for message in response.get('Messages', []):
    body = json.loads(message['Body'])
    
    # Procesar
    process_message(body)
    
    # Eliminar después de procesar
    sqs.delete_message(
        QueueUrl=queue_url,
        ReceiptHandle=message['ReceiptHandle']
    )
```

---

## Worker Loop

```python
def worker():
    while True:
        response = sqs.receive_message(
            QueueUrl=queue_url,
            MaxNumberOfMessages=10,
            WaitTimeSeconds=20
        )
        
        for message in response.get('Messages', []):
            try:
                process(message)
                sqs.delete_message(QueueUrl=queue_url, ReceiptHandle=message['ReceiptHandle'])
            except Exception as e:
                logger.error(f"Failed: {e}")
                # Message volverá a queue después de visibility timeout
```

---

## Conceptos Relacionados

- [[RabbitMQ]] - Alternative
- [[Celery Task Queues]] - Workers
- [[AWS Lambda]] - Trigger
- [[Software Engineering]] - Índice

---

*"Decouple with queues."*
