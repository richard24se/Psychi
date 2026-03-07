# n8n Architecture 🏗️

> Arquitectura interna de n8n: Server, Workers, y Webhooks.

---

## Componentes Principales

```mermaid
graph TD
    User[User / Client] -->|HTTP / HTTPS| LB[Load Balancer / Nginx]
    LB -->|Port 5678| Main[n8n Main Instance]
    
    subgraph "n8n Core"
        Main -->|Manage| UI[Editor UI - Vue.js]
        Main -->|Execute| WE[Workflow Engine]
        Main -->|Listen| WH[Webhook Listener]
    end
    
    subgraph "Data & Scale"
        Main -->|Read/Write| DB[(PostgreSQL)]
        Main -->|Task Queue| Redis[Redis]
        Redis -->|Pick Job| Worker1[Worker Instance 1]
        Redis -->|Pick Job| Worker2[Worker Instance 2]
    end
    
    style Main fill:#ff6d5a,stroke:#333,stroke-width:2px,color:white
    style Worker1 fill:#ff6d5a,stroke:#333,stroke-width:2px,color:white
    style Worker2 fill:#ff6d5a,stroke:#333,stroke-width:2px,color:white
    style DB fill:#336791,stroke:#333,stroke-width:2px,color:white
    style Redis fill:#d82c20,stroke:#333,stroke-width:2px,color:white
```

### 1. Main Instance
El servidor principal de n8n. Maneja:
- **Editor UI:** La interfaz gráfica donde diseñas workflows.
- **REST API:** API para controlar n8n externamente.
- **Webhook Listener:** Recibe peticiones HTTP entrantes.
- **Workflow Orchestrator:** Decide cuándo ejecutar workflows.

### 2. Database (PostgreSQL)
Almacena:
- **Workflows:** Definiciones JSON de tus flujos.
- **Credentials:** Credenciales encriptadas (API keys, tokens).
- **Executions:** Historial de ejecuciones (logs, datos paso a paso).

### 3. Scaling Mode (Queue Mode)
Para alta disponibilidad y carga pesada:
- **Redis:** Actúa como cola de mensajes.
- **Workers:** Instancias de n8n sin UI que solo procesan trabajos.
- Permite escalar horizontalmente agregando más workers.

---

## Ciclo de Vida de una Ejecución

```mermaid
sequenceDiagram
    participant Trigger as Trigger (Webhook/Cron)
    participant Engine as Workflow Engine
    participant NodeA as Node A
    participant NodeB as Node B
    participant DB as Database

    Trigger->>Engine: Event Received
    Engine->>DB: Create Execution ID (Running)
    
    Engine->>NodeA: Execute(Input Data)
    NodeA-->>Engine: Output Items []
    
    Engine->>NodeB: Execute(NodeA Output)
    NodeB-->>Engine: Output Items []
    
    Engine->>DB: Update Execution (Success)
    Engine-->>Trigger: Response (if webhook)
```

---

## Conceptos Relacionados

- [[n8n Installation]] - Cómo desplegar esta arquitectura
- [[n8n Deployment]] - Configuración de producción
- [[n8n Core Concepts]] - Entendiendo workflows
