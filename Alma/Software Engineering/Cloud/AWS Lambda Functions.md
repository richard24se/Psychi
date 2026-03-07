# AWS Lambda Functions ⚡

> Serverless compute con AWS Lambda.

---

## Handler

```python
import json
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)

def handler(event, context):
    """Lambda handler."""
    logger.info("Event: %s", json.dumps(event))
    
    body = json.loads(event.get('body', '{}'))
    
    result = process(body)
    
    return {
        'statusCode': 200,
        'headers': {'Content-Type': 'application/json'},
        'body': json.dumps({'result': result}),
    }
```

---

## API Gateway Integration

```yaml
# serverless.yml (Serverless Framework)
service: myapi
provider:
  name: aws
  runtime: python3.12
  region: us-east-1
functions:
  getUsers:
    handler: handlers.get_users
    events:
      - http:
          path: /users
          method: get
  createUser:
    handler: handlers.create_user
    events:
      - http:
          path: /users
          method: post
```

---

## Triggers

| Trigger | Caso de Uso |
|---------|-------------|
| API Gateway | REST API |
| S3 | File processing |
| SQS | Queue processing |
| DynamoDB Streams | Change data capture |
| CloudWatch Events | Scheduled tasks |
| SNS | Notifications |

---

## Conceptos Relacionados

- [[AWS S3 and Storage]] - S3
- [[AWS DynamoDB]] - DynamoDB
- [[GCP Cloud Run]] - GCP alternativa
- [[Terraform Modules]] - IaC

---

*"Lambda: pay only for what you compute."*
