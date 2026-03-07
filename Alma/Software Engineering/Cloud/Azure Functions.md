# Azure Functions 🔵

> Serverless compute en Microsoft Azure.

---

## Python Function

```python
import azure.functions as func
import json
import logging

app = func.FunctionApp()

@app.route(route="users", methods=["GET"])
def get_users(req: func.HttpRequest) -> func.HttpResponse:
    logging.info("Getting users")
    users = fetch_users()
    return func.HttpResponse(json.dumps(users), mimetype="application/json")

@app.timer_trigger(schedule="0 */5 * * * *", arg_name="timer")
def cleanup_task(timer: func.TimerRequest):
    logging.info("Running cleanup...")
    cleanup_old_records()
```

---

## Azure vs AWS vs GCP

| Feature | Azure Functions | AWS Lambda | Cloud Run |
|---------|----------------|------------|-----------|
| Triggers | HTTP, Timer, Blob | API GW, S3, SQS | HTTP |
| Cold start | ~1-3s | ~0.5-2s | ~1-5s |
| Free tier | 1M req/month | 1M req/month | 2M req/month |

---

## Conceptos Relacionados

- [[AWS Lambda Functions]] - AWS Lambda
- [[GCP Cloud Run]] - Cloud Run

---

*"Azure Functions: serverless for the Microsoft ecosystem."*
