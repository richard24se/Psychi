# Azure Functions ⚡

> Serverless en Azure con Python.

---

## Estructura

```
function_app/
├── function_app.py
├── host.json
├── requirements.txt
└── local.settings.json
```

---

## HTTP Trigger

```python
import azure.functions as func
import logging

app = func.FunctionApp()


@app.function_name(name="HttpTrigger")
@app.route(route="hello", methods=["GET", "POST"])
def hello(req: func.HttpRequest) -> func.HttpResponse:
    logging.info('Python HTTP trigger processed a request.')
    
    name = req.params.get('name')
    if not name:
        try:
            req_body = req.get_json()
            name = req_body.get('name')
        except ValueError:
            pass
    
    if name:
        return func.HttpResponse(f"Hello, {name}!")
    
    return func.HttpResponse(
        "Pass a name in the query string or request body",
        status_code=400
    )
```

---

## Timer Trigger

```python
@app.function_name(name="ScheduledTask")
@app.schedule(
    schedule="0 */5 * * * *",  # Every 5 minutes
    arg_name="timer",
    run_on_startup=False
)
def scheduled_task(timer: func.TimerRequest):
    if timer.past_due:
        logging.info('Timer is past due!')
    
    logging.info('Running scheduled task')
```

---

## Blob Trigger

```python
@app.function_name(name="BlobProcessor")
@app.blob_trigger(
    arg_name="blob",
    path="container/{name}",
    connection="AzureWebJobsStorage"
)
def process_blob(blob: func.InputStream):
    logging.info(f"Blob trigger: {blob.name}, {blob.length} bytes")
    content = blob.read()
```

---

## Conceptos Relacionados

- [[AWS Lambda]] - AWS equivalent
- [[GCP Cloud Run]] - GCP
- [[Azure Overview]] - Azure services
- [[Software Engineering]] - Índice

---

*"Serverless on Azure."*
