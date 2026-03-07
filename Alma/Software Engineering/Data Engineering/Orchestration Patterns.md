# Orchestration Patterns 🎭

> Patrones de orquestación para data pipelines complejos.

---

## DAG Patterns

| Patrón | Uso |
|--------|-----|
| **Linear** | A → B → C |
| **Fan-out** | A → [B, C, D] → E |
| **Conditional** | A → if(x) B else C |
| **Dynamic** | Generar tareas en runtime |
| **Sensor** | Esperar evento externo |

---

## Fan-Out Pattern

```python
from airflow.decorators import dag, task

@dag(schedule='@daily')
def fan_out_pipeline():
    @task
    def extract():
        return ['us', 'pe', 'mx', 'co']
    
    @task
    def process_country(country):
        return fetch_and_transform(country)
    
    @task
    def consolidate(results):
        merge_all(results)
    
    countries = extract()
    results = process_country.expand(country=countries)  # Dynamic fan-out
    consolidate(results)
```

---

## Retry Strategies

| Estrategia | Cuándo |
|-----------|--------|
| **Fixed** | Errores transitorios simples |
| **Exponential backoff** | APIs con rate limits |
| **Linear** | Descongestionar load |
| **Circuit breaker** | Servicio caído |

```python
default_args = {
    'retries': 3,
    'retry_delay': timedelta(minutes=5),
    'retry_exponential_backoff': True,
    'max_retry_delay': timedelta(minutes=30),
}
```

---

## Conceptos Relacionados

- [[Apache Airflow]] - Airflow
- [[Data Pipeline Patterns]] - Pipeline patterns
- [[Event-Driven Architecture]] - Events

---

*"Orchestrate complexity, deliver simplicity."*
