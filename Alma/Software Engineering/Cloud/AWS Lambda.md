# AWS Lambda 🔥

> Funciones serverless en AWS.

---

## Handler

```python
# handler.py
import json
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event, context):
    """Handler principal de Lambda."""
    logger.info(f"Event: {json.dumps(event)}")
    
    # Procesar evento
    body = json.loads(event.get('body', '{}'))
    
    return {
        'statusCode': 200,
        'headers': {'Content-Type': 'application/json'},
        'body': json.dumps({'message': 'Success', 'data': body})
    }
```

---

## API Gateway Integration

```python
def api_handler(event, context):
    """Handler para API Gateway."""
    http_method = event['httpMethod']
    path = event['path']
    
    if http_method == 'GET':
        return get_handler(event)
    elif http_method == 'POST':
        return post_handler(event)
    
    return {'statusCode': 405, 'body': 'Method not allowed'}
```

---

## Deploy con SAM

```yaml
# template.yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  MyFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: handler.lambda_handler
      Runtime: python3.11
      MemorySize: 256
      Timeout: 30
      Events:
        Api:
          Type: Api
          Properties:
            Path: /api
            Method: ANY
```

---

## Conceptos Relacionados

- [[AWS Overview]] - Servicios AWS
- [[GCP Cloud Run]] - Alternativa GCP
- [[Serverless Patterns]] - Patrones
- [[Software Engineering]] - Índice

---

*"Run code without thinking about servers."*
