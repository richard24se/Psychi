# n8n Sub-Workflows 🧩

> Modularización: divide workflows complejos en piezas reutilizables.

---

## ¿Por qué usarlos?

1. **Reutilización:** Un workflow de "Enviar Notificación" usado por 10 procesos distintos.
2. **Organización:** Dividir un monsturo de 100 nodos en 5 workflows de 20.
3. **Iteración:** Actualizar la lógica en un solo lugar.

---

## Arquitectura

```mermaid
graph LR
    subgraph "Parent Workflow"
        Trigger --> Prep[Prepare Data]
        Prep --> Execute[Execute Workflow Node]
        Execute --> Finish[Finish]
    end
    
    subgraph "Sub-Workflow"
        Execute -.->|Input Data| SubTrigger[Execute Workflow Trigger]
        SubTrigger --> Logic[...]
        Logic --> SubFinish[Return Data]
        SubFinish -.->|Output Data| Execute
    end
```

### Parent Workflow
Usa el nodo **Execute Workflow**.
- **Source:** Database (ID) o Local File.
- **Workflow ID:** Selecciona el sub-workflow.
- **Data Forwarding:** Envía todos los items input al sub-workflow.

### Sub-Workflow
Inicia con el trigger **Execute Workflow Trigger**.
- Recibe los datos del padre.
- Ejecuta lógica.
- (Opcional) Termina con últimos datos output, que regresan al padre.

---

## Patterns de Datos

### 1-to-1 Processing
El nodo `Execute Workflow` llama al sub-workflow **una sola vez**, pasándole *todos* los items como un array.

### Loop Processing
Si quieres llamar al sub-workflow **por cada item** individualmente:
1. Usa un nodo **Split In Batches** (Size=1) antes del Execute Workflow.
2. O habilita la iteración dentro del sub-workflow.

---

## Conceptos Relacionados

- [[n8n Core Concepts]] - Data flow
- [[n8n Error Handling]] - Errores en sub-workflows se propagan al padre
