# n8n ETL Pipelines 📊

> Caso de uso: Extract, Transform, Load. Mover datos masivos periódicamente.

---

## Flujo Logic

```mermaid
graph LR
    Cron[Schedule: Daily 2am] --> Extract[Extract: SQL/API]
    Extract --> Batch[Split Batches: 100]
    Batch --> Loop[Loop]
    Loop --> Transform[Transform: Clean/Format]
    Transform --> Load[Load: Data Warehouse]
    Load --> Check[Wait: Rate Limit]
    Check --> Loop
    Loop --> Done[Done]
    Done --> Notify[Email Report]
```

## Estrategias de Performance

### 1. Paginación y Batches
Nunca intentes cargar 1 millón de filas en memoria.
- Usa **Split In Batches** para procesar de a 100 o 500 items.
- n8n libera memoria después de cada batch.

### 2. Cursor-based Sync
Para sincronizaciones incrementales:
1. Lee `last_sync_date` de una DB local o variable estática.
2. Consulta la API: `GET /orders?updated_at_gt={{ last_sync_date }}`.
3. Al finalizar, actualiza `last_sync_date`.

### 3. Transformaciones con Code Node
Para lógica compleja de limpieza, el nodo **Code** es 100x más rápido que usar múltiples nodos `Set` o `Function Item`.

---

## Conceptos Relacionados

- [[n8n Flow Control]] - Loops y Splits
- [[n8n Code Nodes]] - Transformación eficiente
