# n8n Core Concepts 🧠

> Conceptos fundamentales para entender cómo n8n procesa datos.

---

## Estructura de Datos

En n8n, **todo** es un array de objetos. Cada objeto tiene dos propiedades principales: `json` y `binary`.

```json
[
  {
    "json": {
      "name": "Juan Pérez",
      "email": "juan@example.com",
      "id": 123
    },
    "binary": {
      "profile_pic": {
        "data": "base64...",
        "mimeType": "image/jpeg",
        "fileName": "profile.jpg"
      }
    }
  },
  {
    "json": {
      "name": "Ana Gómez",
      "email": "ana@example.com",
      "id": 124
    }
  }
]
```

### JSON Data
Datos estructurados que vienen de APIs, webhooks o bases de datos. Son accesibles via expresiones como `{{ $json.email }}`.

### Binary Data
Archivos (imágenes, PDFs, CSVs). No se manipulan directamente como texto, sino que se pasan de un nodo a otro (ej: HTTP Reques -> AWS S3 upload).

---

## Ejecución del Workflow

El motor de n8n ejecuta los nodos secuencialmente, pero procesa los datos nodo por nodo.

```mermaid
graph LR
    Trigger[Trigger: 1 item] -->|Output: [Item1]| NodeA
    NodeA[Node A: Split] -->|Output: [Item1, Item2]| NodeB
    NodeB[Node B: Enrich] -->|Output: [Item1+, Item2+]| NodeC
    NodeC[Node C: Filter] -->|Output: [Item1+]| End
```

### Loop Automático
La mayoría de los nodos (HTTP Request, Set, Database) iteran **automáticamente** sobre todos los items de entrada. 

> [!TIP]
> No necesitas un nodo "Loop" explícito a menos que quieras hacer sub-paginación o lógica de control de flujo compleja. Si le pasas 100 items a un nodo "Send Email", enviará 100 emails.

---

## Expressions (Expresiones)

El lenguaje de scripting ligero de n8n (basado en JavaScript) para conectar datos.

| Expresión | Descripción |
|-----------|-------------|
| `{{ $json.field }}` | Valor del item actual |
| `{{ $('Node Name').item.json.field }}` | Valor de un nodo anterior específico |
| `{{ $now }}` | Fecha y hora actual (Luxon object) |
| `{{ $vars.MY_VAR }}` | Variable de entorno global |
| `{{ $execution.id }}` | ID único de la ejecución actual |

### JavaScript Methods
Puedes usar métodos de JS dentro de las expresiones:
```javascript
{{ $json.name.toUpperCase().split(' ')[0] }}
```

---

## Nodes vs Credentials

- **Nodes:** Define *qué* hacer (lógica). Se guardan en el archivo del workflow.
- **Credentials:** Define *cómo* autenticarse. Se guardan encriptadas en la DB, separadas del workflow.

> [!WARNING]
> Nunca hardcodees API Keys en los parámetros de los nodos. Usa siempre el sistema de Credenciales de n8n para seguridad y portabilidad.

---

## Conceptos Relacionados

- [[n8n Code Nodes]] - Manipulación avanzada con JS/Python
- [[n8n trigger Nodes]] - Cómo inician los datos
