# Apache Airflow 🌪️

> Orquestación de workflows y pipelines de datos.

---

## Contenido

1. [Conceptos](#conceptos)
2. [DAGs](#dags)
3. [Operators](#operators)
4. [Best Practices](#best-practices)

---

## Conceptos

```
┌─────────────────────────────────────────────────────────────────┐
│                      Apache Airflow                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Scheduler  →  Web Server  →  Executor  →  Workers              │
│      ↓              ↓            ↓           ↓                  │
│  Parse DAGs    UI/API    Distribute    Execute Tasks            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## DAGs

```python
# dags/example_dag.py
"""DAG de ejemplo con Airflow."""
from datetime import datetime, timedelta
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.operators.bash import BashOperator
import logging

logger = logging.getLogger(__name__)

default_args = {
    "owner": "richard",
    "depends_on_past": False,
    "email_on_failure": True,
    "email_on_retry": False,
    "retries": 3,
    "retry_delay": timedelta(minutes=5),
}

with DAG(
    dag_id="etl_pipeline",
    default_args=default_args,
    description="Pipeline ETL diario",
    schedule_interval="0 5 * * *",  # 5 AM daily
    start_date=datetime(2024, 1, 1),
    catchup=False,
    tags=["etl", "production"],
) as dag:

    def extract(**context):
        """Extrae datos de la fuente."""
        logger.info("Extracting data...")
        data = {"rows": 1000, "source": "api"}
        context["ti"].xcom_push(key="extract_result", value=data)
        return data

    def transform(**context):
        """Transforma datos."""
        ti = context["ti"]
        data = ti.xcom_pull(task_ids="extract", key="extract_result")
        logger.info(f"Transforming {data['rows']} rows")
        data["transformed"] = True
        return data

    def load(**context):
        """Carga datos al destino."""
        logger.info("Loading to warehouse...")
        return {"status": "success"}

    extract_task = PythonOperator(
        task_id="extract",
        python_callable=extract,
    )

    transform_task = PythonOperator(
        task_id="transform",
        python_callable=transform,
    )

    load_task = PythonOperator(
        task_id="load",
        python_callable=load,
    )

    notify_task = BashOperator(
        task_id="notify",
        bash_command='echo "Pipeline completed at $(date)"',
    )

    # Definir dependencias
    extract_task >> transform_task >> load_task >> notify_task
```

---

## Operators

```python
# operators.py
"""Operators comunes de Airflow."""
from airflow.providers.http.operators.http import SimpleHttpOperator
from airflow.providers.postgres.operators.postgres import PostgresOperator
from airflow.operators.python import BranchPythonOperator
from airflow.operators.empty import EmptyOperator

# HTTP Operator
fetch_api = SimpleHttpOperator(
    task_id="fetch_api",
    http_conn_id="api_connection",
    endpoint="/data",
    method="GET",
)

# SQL Operator
run_query = PostgresOperator(
    task_id="run_query",
    postgres_conn_id="postgres_default",
    sql="SELECT * FROM users WHERE active = true",
)

# Branch Operator
def choose_branch(**context):
    if context["params"]["env"] == "prod":
        return "prod_task"
    return "dev_task"

branching = BranchPythonOperator(
    task_id="branching",
    python_callable=choose_branch,
)
```

---

## Best Practices

| Practice | Descripción |
|----------|-------------|
| **Idempotent tasks** | Tasks deben producir mismo resultado |
| **XCom pequeño** | Solo metadata, no datos grandes |
| **Atomicidad** | Una tarea = una operación |
| **Timeouts** | Siempre configurar execution_timeout |
| **Logging** | Usar logger apropiado |
| **Testing** | Test DAGs localmente |

---

## Conceptos Relacionados

- [[CI-CD Pipelines]] - Integración con CI/CD
- [[Docker Containerization]] - Airflow en Docker
- [[Redis Caching]] - Celery executor
- [[Software Engineering]] - Índice principal

---

*"Airflow: Author, schedule, and monitor workflows."*
