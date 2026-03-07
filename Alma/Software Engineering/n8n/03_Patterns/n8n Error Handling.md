# n8n Error Handling Patterns 🛡️

> Estrategias para manejar fallos y reintentos en flujos críticos.

---

## Estrategias Principales

1. **Retry on Fail:** Reintentar el mismo nodo.
2. **Error Workflow:** Workflow dedicado para alertas.
3. **Continue on Fail:** Ignorar el error y seguir.
4. **Try/Catch Pattern:** Lógica condicional post-error.

---

## 1. Retry on Fail

Ideal para fallos transitorios (Network timeout, API rate limit).

**Configuración del Nodo:**
- `Settings` -> `Retry on Fail`: Toggle On.
- `Max Tries`: 3.
- `Wait Between Tries`: 1000ms.

---

## 2. Error Workflow (Global Handler)

Si *cualquier* nodo falla y detiene la ejecución, n8n dispara un workflow de error configurado.

**Configuración del Workflow:**
- `Workflow Settings` -> `Error Workflow`: Seleccionar "Global Error Handler".

```mermaid
graph TD
    subgraph "Main Workflow"
        Trigger --> NodeA
        NodeA -->|Error!| X[Stop Execution]
    end
    
    X -.->|Trigger| ErrorWF[Error Workflow]
    
    subgraph "Error Workflow"
        ErrorTrigger[Error Trigger] --> Slack[Slack Alert]
        Slack --> Email[Email Support]
    end
    
    style X fill:#ff0000,color:white
    style ErrorTrigger fill:#ff0000,color:white
```

### Datos del Error Trigger
El nodo `Error Trigger` recibe:
- `executionId`
- `error.message`
- `error.stack`
- `workflow.name`
- `failedNode.name`

---

## 3. Continue on Fail (Soft Fail)

Permite que el flujo continúe aunque un nodo falle. El nodo devuelve un objeto con el error en lugar de detenerse.

**Configuración del Nodo:**
- `Settings` -> `On Error`: `Continue`.

```mermaid
graph TD
    HTTP[HTTP Request] -->|Success| SuccessPath
    HTTP -->|Fail| ErrorPath
    
    SuccessPath --> SaveDB[Save Data]
    ErrorPath --> LogError[Log Error to Sheet]
```

**Output del nodo fallido:**
```json
{
  "json": {
    "error": "404 Not Found",
    "details": "..."
  }
}
```

---

## 4. Try/Catch Pattern (Switch)

Combina "Continue on Fail" con un nodo `Switch` o `IF` para manejar lógica.

1. **Node A:** `On Error: Continue`.
2. **Node B (IF):** Checks `{{ $json.error }}` exists.
3. **True:** Manejar error (Alert, Fallback).
4. **False:** Continuar proceso normal.

---

## Conceptos Relacionados

- [[n8n Sub-Workflows]] - Aislar lógica riesgosa
- [[n8n Monitoring]] - Ver historial de errores
