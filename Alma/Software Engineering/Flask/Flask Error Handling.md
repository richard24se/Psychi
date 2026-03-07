# Flask Error Handling ⚠️

> Manejo centralizado de errores en Flask.

---

## Error Handlers

```python
from flask import jsonify
import logging

logger = logging.getLogger(__name__)

@app.errorhandler(400)
def bad_request(error):
    return jsonify({'error': 'Bad request', 'message': str(error)}), 400

@app.errorhandler(404)
def not_found(error):
    return jsonify({'error': 'Resource not found'}), 404

@app.errorhandler(500)
def server_error(error):
    logger.error("Internal error: %s", error)
    return jsonify({'error': 'Internal server error'}), 500

@app.errorhandler(Exception)
def handle_exception(error):
    logger.exception("Unhandled exception: %s", error)
    return jsonify({'error': 'Unexpected error', 'message': str(error)}), 500
```

---

## Custom Exceptions

```python
class AppError(Exception):
    def __init__(self, message, status_code=400, payload=None):
        super().__init__()
        self.message = message
        self.status_code = status_code
        self.payload = payload

class NotFoundError(AppError):
    def __init__(self, resource, id):
        super().__init__(f"{resource} {id} not found", status_code=404)

class ValidationError(AppError):
    def __init__(self, errors):
        super().__init__("Validation failed", status_code=422, payload={'errors': errors})

@app.errorhandler(AppError)
def handle_app_error(error):
    response = {'error': error.message}
    if error.payload:
        response.update(error.payload)
    return jsonify(response), error.status_code

# Uso
@app.route('/api/users/<int:id>')
def get_user(id):
    user = User.query.get(id)
    if not user:
        raise NotFoundError('User', id)
    return jsonify(user.to_dict())
```

---

## Conceptos Relacionados

- [[Flask Application Factory]] - Setup
- [[Flask RESTful APIs]] - Error en APIs
- [[Go Error Handling]] - Errores en Go
- [[Error Handling Patterns]] - Patrones generales

---

*"Handle errors gracefully, not accidentally."*
