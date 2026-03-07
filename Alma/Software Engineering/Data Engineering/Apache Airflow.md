# Apache Airflow ⏰

> Orquestación de workflows y data pipelines.

---

## DAG Básico

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.operators.bash import BashOperator
from datetime import datetime, timedelta

default_args = {
    'owner': 'data-team',
    'retries': 2,
    'retry_delay': timedelta(minutes=5),
    'email_on_failure': True,
}

with DAG(
    'etl_pipeline',
    default_args=default_args,
    schedule='0 8 * * *',  # 8am daily
    start_date=datetime(2025, 1, 1),
    catchup=False,
    tags=['etl', 'production'],
) as dag:

    extract = PythonOperator(
        task_id='extract_data',
        python_callable=extract_from_api,
    )
    
    transform = PythonOperator(
        task_id='transform_data',
        python_callable=transform_data,
    )
    
    load = PythonOperator(
        task_id='load_to_warehouse',
        python_callable=load_to_bigquery,
    )
    
    notify = BashOperator(
        task_id='send_notification',
        bash_command='echo "ETL complete" | mail -s "ETL Done" team@example.com',
    )

    extract >> transform >> load >> notify
```

---

## TaskFlow API (Airflow 2.0+)

```python
from airflow.decorators import dag, task

@dag(schedule='@daily', start_date=datetime(2025, 1, 1), catchup=False)
def etl_pipeline():
    
    @task
    def extract():
        return fetch_data_from_api()
    
    @task
    def transform(data):
        return clean_and_transform(data)
    
    @task
    def load(data):
        save_to_warehouse(data)
    
    raw = extract()
    cleaned = transform(raw)
    load(cleaned)

etl_pipeline()
```

---

## Sensors y Triggers

```python
from airflow.sensors.filesystem import FileSensor
from airflow.sensors.external_task import ExternalTaskSensor

wait_for_file = FileSensor(
    task_id='wait_for_file',
    filepath='/data/input/daily_export.csv',
    poke_interval=60,
    timeout=3600,
)
```

---

## Conceptos Relacionados

- [[Apache Spark Fundamentals]] - Spark + Airflow
- [[dbt Data Transformation]] - dbt
- [[Data Pipeline Patterns]] - Patterns
- [[Apache Kafka Fundamentals]] - Kafka

---

*"Airflow: orchestrate anything, anywhere."*
