# AWS DynamoDB 🗄️

> Base de datos NoSQL serverless de AWS.

---

## Setup

```bash
pip install boto3
```

```python
import boto3


dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('users')
```

---

## Operaciones CRUD

```python
# Create
table.put_item(Item={
    'user_id': '123',
    'email': 'john@example.com',
    'name': 'John',
    'created_at': '2024-01-01'
})

# Read
response = table.get_item(Key={'user_id': '123'})
item = response.get('Item')

# Update
table.update_item(
    Key={'user_id': '123'},
    UpdateExpression='SET #name = :name',
    ExpressionAttributeNames={'#name': 'name'},
    ExpressionAttributeValues={':name': 'John Doe'}
)

# Delete
table.delete_item(Key={'user_id': '123'})
```

---

## Query

```python
from boto3.dynamodb.conditions import Key, Attr


# Query por partition key
response = table.query(
    KeyConditionExpression=Key('user_id').eq('123')
)

# Con sort key
response = table.query(
    KeyConditionExpression=(
        Key('user_id').eq('123') & 
        Key('created_at').begins_with('2024')
    )
)

# Scan con filtro
response = table.scan(
    FilterExpression=Attr('status').eq('active')
)
```

---

## Batch Operations

```python
# Batch write
with table.batch_writer() as batch:
    for user in users:
        batch.put_item(Item=user)

# Batch get
response = dynamodb.batch_get_item(
    RequestItems={
        'users': {
            'Keys': [{'user_id': '1'}, {'user_id': '2'}]
        }
    }
)
```

---

## Conceptos Relacionados

- [[AWS Lambda]] - Serverless
- [[MongoDB Python]] - Document DB
- [[Redis Caching]] - Caching
- [[Software Engineering]] - Índice

---

*"NoSQL at any scale."*
