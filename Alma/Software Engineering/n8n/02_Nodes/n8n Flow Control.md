# n8n Flow Control 🔀

> Nodos para lógica condicional, bucles y manipulación de estructura.

---

## IF / Switch Nodes

Decisiones lógicas en el flujo.

```mermaid
graph TD
    Input --> IF{Condition?}
    IF -->|True| PathA[Action A]
    IF -->|False| PathB[Action B]
```

- **IF:** Booleano (True/False). Ej: `Amount > 100`.
- **Switch:** Múltiples rutas. Ej: `Status` es "New", "InProgress", o "Done".

---

## Merge Node

Combina datos de múltiples ramas.

| Modo | Descripción |
|------|-------------|
| **Append** | Pone items de Input 2 después de Input 1. (Concatenar arrays) |
| **Merge by Key** | SQL Join. Une items de ambos inputs que compartan un ID (ej: `email`). |
| **Wait for Both** | Espera a que ambas ramas terminen antes de continuar, sin combinar datos. |

---

## Loop Over Items

Aunque n8n itera automáticamente, este nodo es útil para:
1. **Sub-workflows:** Llamar a otro workflow por cada item.
2. **Rate Limiting:** Procesar de 1 en 1 con un nodo "Wait" dentro.
3. **Error Handling Individual:** Si un item falla, no detiene todo el proceso.

```mermaid
graph LR
    Start --> Loop[Loop Over Items]
    Loop -->|Item| Process[Process Single]
    Process -->|Wait 1s| Loop
    Loop -->|Done| EndWithAll[End]
```

---

## Split In Batches

Procesa grandes volúmenes de datos en lotes pequeños para no saturar APIs o memoria.

1. **Input:** 10,000 filas.
2. **Configuration:** Batch size = 100.
3. **Flow:** El workflow hace un loop "macro" 100 veces.

---

## Wait Node

Pausa la ejecución.

- **Time Amount:** Espera X segundos/minutos.
- **Specific Time:** Espera hasta una fecha/hora.
- **Webhook:** Espera hasta que se llame a un webhook específico (Callback pattern).

---

## Conceptos Relacionados

- [[n8n Sub-Workflows]] - Modularización
- [[n8n Error Handling]] - Estrategias de fallo
