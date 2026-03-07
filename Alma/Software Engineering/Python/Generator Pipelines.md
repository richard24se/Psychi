# Generator Pipelines 🔗

> Encadenar generators para crear pipelines de procesamiento eficientes.

---

## Pipeline Básico

```python
def read_logs(path):
    """Stage 1: Leer archivo."""
    with open(path) as f:
        for line in f:
            yield line.strip()

def parse_json(lines):
    """Stage 2: Parsear JSON."""
    for line in lines:
        try:
            yield json.loads(line)
        except json.JSONDecodeError:
            continue

def filter_errors(records):
    """Stage 3: Filtrar errores."""
    for record in records:
        if record.get("level") == "ERROR":
            yield record

def extract_messages(records):
    """Stage 4: Extraer mensaje."""
    for record in records:
        yield record["message"]

# Pipeline encadenado - LAZY todo el camino
pipeline = extract_messages(
    filter_errors(
        parse_json(
            read_logs("app.log")
        )
    )
)

for message in pipeline:
    print(message)
```

---

## Con functools.reduce

```python
from functools import reduce

def pipeline(*stages):
    """Crear pipeline composable."""
    def execute(data):
        return reduce(lambda d, stage: stage(d), stages, data)
    return execute

# Uso
log_pipeline = pipeline(
    read_logs,
    parse_json,
    filter_errors,
    extract_messages,
)

for msg in log_pipeline("app.log"):
    print(msg)
```

---

## Async Generator Pipelines

```python
async def fetch_pages(base_url, max_pages=100):
    """Stage 1: Fetch páginas."""
    async with aiohttp.ClientSession() as session:
        for page in range(1, max_pages + 1):
            async with session.get(f"{base_url}?page={page}") as resp:
                data = await resp.json()
                if not data["results"]:
                    break
                yield data["results"]

async def flatten(pages):
    """Stage 2: Flatten listas."""
    async for page in pages:
        for item in page:
            yield item

async def transform(items):
    """Stage 3: Transformar."""
    async for item in items:
        yield {"id": item["id"], "name": item["name"].upper()}

# Pipeline async
async def main():
    pipeline = transform(flatten(fetch_pages("https://api.example.com/users")))
    async for user in pipeline:
        await save_user(user)
```

---

## ETL Pipeline Real

```python
def etl_pipeline(source_path, target_db):
    """Pipeline ETL completo."""
    # Extract
    raw = read_csv_lazy(source_path)
    
    # Transform
    validated = (row for row in raw if validate(row))
    cleaned = (clean(row) for row in validated)
    enriched = (enrich(row) for row in cleaned)
    
    # Load (en batches)
    for batch in batched(enriched, 1000):
        target_db.bulk_insert(batch)
```

---

## Conceptos Relacionados

- [[Lazy Evaluation Patterns]] - Lazy evaluation
- [[Uvloop and Event Loop Optimization]] - Async
- [[Non-Blocking IO Architecture]] - Non-blocking

---

*"Generator pipelines: Unix pipes for Python data."*
