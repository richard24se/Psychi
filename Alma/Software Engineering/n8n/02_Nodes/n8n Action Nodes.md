# n8n Action Nodes 🛠️

> Nodos que realizan tareas: HTTP Requests, Database ops, Emails, etc.

---

## HTTP Request Node

El nodo "navaja suiza". Conecta con cualquier API REST/GraphQL.

### Flow Typical

```mermaid
sequenceDiagram
    participant WF as Workflow
    participant HTTP as HTTP Node
    participant External as External API

    WF->>HTTP: Input JSON
    HTTP->>External: POST /api/resource (Auth Header)
    External-->>HTTP: 200 OK { data: ... }
    HTTP-->>WF: Output JSON (API Response)
```

### Configuración Clave
- **Authentication:** Predefined Credential o Generic Credential type.
- **Query Parameters:** `?key=value`.
- **Body Parameters:** JSON enviado en el request.
- **Options -> Pagination:** Automáticamente navega páginas (Next URL o Offset).

---

## Database Nodes

PostgreSQL, MySQL, MongoDB, Redis, etc.

| Operación | Uso Típico |
|-----------|------------|
| **Insert** | Guardar nuevos leads/registros. |
| **Update** | Actualizar estado (ej: "Procesado"). |
| **Upsert** | Insertar si no existe, actualizar si existe. |
| **Select** | Leer datos para procesar. |
| **Execute Query** | SQL complejo o joins manuales. |

### Ejemplo: Batch Insert
Para insertar 1000 filas eficientemente:
1. Usa el nodo **PostgreSQL**.
2. Operación **Insert**.
3. Activa la opción "Batch" o asegúrate que el input sea un array de 1000 items. n8n optimiza el insert.

---

## Productivity Nodes

- **Send Email:** SMTP, Gmail, Outlook. Soporta HTML y attachmentes binarios.
- **Slack / Discord / Teams:** Mensajería y alertas.
- **Google Sheets / Excel:** Lectura/Escritura de reportes.
- **Read/Write File:** Operaciones de sistema de archivos local.

---

## Conceptos Relacionados

- [[n8n Core Concepts]] - Cómo iteran los nodos
- [[n8n Trigger Nodes]] - Inputs
- [[n8n Deployment]] - Acceso a red (Firewalls)
