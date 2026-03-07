# n8n Code Nodes 💻

> Extiende n8n con JavaScript o Python estándar.

---

## Code Node

Permite ejecutar scripts completos. Tienes acceso a librerías estándar y npm (si se configuran).

### Input/Output Structure
- **Input:** `items` (Array de objetos n8n).
- **Return:** Debes retornar un Array de objetos con key `json`.

### JavaScript Ejemplo (Mapping complex)

```javascript
// $input.all() obtiene todos los items del nodo anterior
const items = $input.all();

return items.map(item => {
  const data = item.json;
  
  // Lógica custom
  const fullName = `${data.firstName} ${data.lastName}`;
  const isAdult = data.age >= 18;
  const tags = data.interests ? data.interests.split(',') : [];

  return {
    json: {
      id: data.id,
      fullName_formatted: fullName,
      category: isAdult ? 'Adult' : 'Minor',
      firstTag: tags[0] || 'None',
      processedAt: new Date().toISOString()
    }
  }
});
```

### Python Ejemplo (Data Science simple)

```python
# _input.all() en Python
items = _input.all()
output = []

for item in items:
    data = item.json
    
    # Python logic
    score = data['value'] * 1.2
    
    if 'text' in data:
        data['text_upper'] = data['text'].upper()
        
    output.append({
        "json": {
            "original_id": data['id'],
            "score": score,
            "processed_text": data.get('text_upper', '')
        }
    })

return output
```

---

## Librerías Externas

Para usar librerías npm (ej: `lodash`, `moment`) o pip:

1. **Docker Env:** Agregar variable `NODE_FUNCTION_ALLOW_EXTERNAL=lodash,moment`
2. **Code Node:** 
   ```javascript
   const _ = require('lodash');
   // ...
   ```

---

## Conceptos Relacionados

- [[n8n Core Concepts]] - Estructura de datos JSON
- [[n8n Action Nodes]] - Usar el output en otros nodos
