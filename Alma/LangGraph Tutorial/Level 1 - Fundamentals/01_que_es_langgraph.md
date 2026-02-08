# 01 - ¿Qué es LangGraph?

## El Problema

Los LLMs son stateless. Cada llamada es independiente. Pero los agentes necesitan:
- **Estado persistente** entre pasos
- **Flujos de control** complejos (loops, branches)
- **Coordinación** entre múltiples agentes
- **Interrupción y reanudación** (human-in-the-loop)

## La Solución: Grafos

LangGraph modela agentes como **grafos dirigidos**:
- **Nodos**: Funciones que procesan el estado
- **Edges**: Conexiones que definen el flujo
- **Estado**: Datos que fluyen por el grafo

```
[START] → [Nodo A] → [Nodo B] → [END]
              ↓
         [Nodo C] ←──────┘
```

## ¿Por qué no LangChain LCEL?

| LCEL | LangGraph |
|------|-----------|
| Pipelines lineales | Grafos con ciclos |
| Sin estado | Estado persistente |
| Sin control de flujo | Branching condicional |
| Simple | Agentes complejos |

## Conceptos Clave

### 1. StateGraph
El contenedor principal que define tu grafo.

### 2. State (Estado)
Un TypedDict que fluye por el grafo, acumulando información.

### 3. Nodes (Nodos)
Funciones que reciben el estado, lo procesan, y retornan actualizaciones.

### 4. Edges (Aristas)
Conexiones entre nodos. Pueden ser:
- **Normales**: A → B siempre
- **Condicionales**: A → B o C según condición

### 5. Checkpointing
Guardado del estado para pausar/reanudar.

## Ejemplo Visual

```
         ┌─────────────┐
         │   START     │
         └──────┬──────┘
                ▼
         ┌─────────────┐
         │  Procesar   │
         │  Mensaje    │
         └──────┬──────┘
                ▼
         ┌─────────────┐
    ┌────│ ¿Necesita   │────┐
    │    │ herramienta?│    │
    │    └─────────────┘    │
    ▼ SÍ                    ▼ NO
┌─────────┐          ┌─────────────┐
│ Ejecutar│          │  Responder  │
│   Tool  │          │             │
└────┬────┘          └──────┬──────┘
     │                      │
     └──────────┬───────────┘
                ▼
         ┌─────────────┐
         │    END      │
         └─────────────┘
```

## Próximo Paso

En el siguiente módulo, crearemos nuestro primer grafo funcional.

---

[Siguiente: 02 - Tu Primer Grafo →](02_tu_primer_grafo.md)
