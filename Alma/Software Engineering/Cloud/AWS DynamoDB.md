# AWS DynamoDB 🗃️

> Base de datos NoSQL serverless de AWS.

---

## Conceptos

| Concepto | Descripción |
|----------|-------------|
| **Table** | Colección de items |
| **Partition Key** | Hash key (obligatorio) |
| **Sort Key** | Range key (opcional) |
| **GSI** | Global Secondary Index |
| **LSI** | Local Secondary Index |

---

## Python (boto3)

```python
import boto3

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('Users')

# Put item
table.put_item(Item={'user_id': '123', 'email': 'richard@example.com', 'name': 'Richard'})

# Get item
response = table.get_item(Key={'user_id': '123'})
item = response['Item']

# Query
response = table.query(KeyConditionExpression=Key('user_id').eq('123'))
```

---

## Single Table Design

```
PK              SK                Data
USER#123        PROFILE           {name, email}
USER#123        ORDER#001         {total, status}
ORG#456         MEMBER#USER#123   {role}
```

---

## Conceptos Relacionados

- [[AWS Lambda Functions]] - Lambda + DynamoDB
- [[AWS S3 and Storage]] - S3
- [[MongoDB Patterns]] - MongoDB alternativa
- [[Redis Data Structures]] - Redis

---

*"DynamoDB: millisecond latency at any scale."*
