# Flask RESTful APIs 🔧

> Construir APIs REST con Flask.

---

## Endpoints Básicos

```python
from flask import Flask, request, jsonify

app = Flask(__name__)
books = []

@app.route('/api/books', methods=['GET'])
def list_books():
    page = request.args.get('page', 1, type=int)
    per_page = request.args.get('per_page', 20, type=int)
    start = (page - 1) * per_page
    return jsonify(books[start:start + per_page])

@app.route('/api/books', methods=['POST'])
def create_book():
    data = request.get_json()
    if not data or 'title' not in data:
        return jsonify({'error': 'Title required'}), 400
    books.append(data)
    return jsonify(data), 201

@app.route('/api/books/<int:book_id>', methods=['GET'])
def get_book(book_id):
    if book_id >= len(books):
        return jsonify({'error': 'Not found'}), 404
    return jsonify(books[book_id])

@app.route('/api/books/<int:book_id>', methods=['PUT'])
def update_book(book_id):
    data = request.get_json()
    books[book_id] = data
    return jsonify(data)

@app.route('/api/books/<int:book_id>', methods=['DELETE'])
def delete_book(book_id):
    books.pop(book_id)
    return '', 204
```

---

## Con flask-restful

```python
from flask_restful import Api, Resource, reqparse

api = Api(app)

class BookResource(Resource):
    parser = reqparse.RequestParser()
    parser.add_argument('title', required=True)
    parser.add_argument('price', type=float)
    
    def get(self, book_id):
        book = Book.query.get_or_404(book_id)
        return book.to_dict()
    
    def put(self, book_id):
        args = self.parser.parse_args()
        book = Book.query.get_or_404(book_id)
        book.title = args['title']
        db.session.commit()
        return book.to_dict()

class BookListResource(Resource):
    def get(self):
        books = Book.query.all()
        return [b.to_dict() for b in books]
    
    def post(self):
        args = BookResource.parser.parse_args()
        book = Book(**args)
        db.session.add(book)
        db.session.commit()
        return book.to_dict(), 201

api.add_resource(BookListResource, '/api/books')
api.add_resource(BookResource, '/api/books/<int:book_id>')
```

---

## Marshmallow Serialization

```python
from marshmallow import Schema, fields, validate

class BookSchema(Schema):
    id = fields.Int(dump_only=True)
    title = fields.Str(required=True, validate=validate.Length(min=1))
    price = fields.Float(validate=validate.Range(min=0))

book_schema = BookSchema()
books_schema = BookSchema(many=True)

@app.route('/api/books', methods=['POST'])
def create():
    errors = book_schema.validate(request.json)
    if errors:
        return jsonify(errors), 400
    book = book_schema.load(request.json)
    return jsonify(book_schema.dump(book)), 201
```

---

## Conceptos Relacionados

- [[Flask Application Factory]] - Factory
- [[Flask Blueprints]] - Modularizar APIs
- [[Flask Authentication]] - Auth
- [[Django REST Framework]] - DRF alternativa

---

*"Flask REST: freedom to build APIs your way."*
