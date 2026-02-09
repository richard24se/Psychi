# GCP Firestore 🔥

> Base de datos NoSQL en tiempo real de Google Cloud.

---

## Setup

```bash
pip install google-cloud-firestore
```

```python
from google.cloud import firestore


db = firestore.Client()
```

---

## Operaciones CRUD

```python
# Create/Update
doc_ref = db.collection('users').document('user123')
doc_ref.set({
    'name': 'John',
    'email': 'john@example.com',
    'created_at': firestore.SERVER_TIMESTAMP
})

# Merge update
doc_ref.set({'status': 'active'}, merge=True)

# Read
doc = doc_ref.get()
if doc.exists:
    print(doc.to_dict())

# Delete
doc_ref.delete()
```

---

## Queries

```python
# Simple query
users = db.collection('users').where('status', '==', 'active').stream()

for user in users:
    print(f'{user.id} => {user.to_dict()}')

# Compound query
query = (
    db.collection('orders')
    .where('user_id', '==', 'user123')
    .where('total', '>', 100)
    .order_by('created_at', direction=firestore.Query.DESCENDING)
    .limit(10)
)

# Pagination
last_doc = None
while True:
    query = db.collection('users').limit(100)
    if last_doc:
        query = query.start_after(last_doc)
    
    docs = list(query.stream())
    if not docs:
        break
    
    last_doc = docs[-1]
```

---

## Real-time Listeners

```python
def on_snapshot(doc_snapshot, changes, read_time):
    for doc in doc_snapshot:
        print(f'Received: {doc.to_dict()}')


doc_ref.on_snapshot(on_snapshot)
```

---

## Conceptos Relacionados

- [[MongoDB Python]] - Document DB
- [[AWS DynamoDB]] - DynamoDB
- [[GCP Cloud Run]] - GCP
- [[Software Engineering]] - Índice

---

*"Real-time NoSQL at scale."*
