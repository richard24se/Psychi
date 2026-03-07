# GCP Cloud Run ☁️

> Serverless containers en Google Cloud Platform.

---

## Deploy

```bash
gcloud run deploy myapp \
  --source . \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars DATABASE_URL=$DATABASE_URL

gcloud run deploy myapp \
  --image gcr.io/myproject/myapp:latest \
  --region us-central1 \
  --memory 512Mi \
  --cpu 1 \
  --min-instances 1 \
  --max-instances 10
```

---

## Cloud Run + Cloud SQL

```yaml
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: myapp
spec:
  template:
    metadata:
      annotations:
        run.googleapis.com/cloudsql-instances: myproject:us-central1:mydb
    spec:
      containers:
      - image: gcr.io/myproject/myapp:latest
```

---

## Terraform

```hcl
resource "google_cloud_run_service" "myapp" {
  name     = "myapp"
  location = "us-central1"
  template {
    spec {
      containers {
        image = "gcr.io/${var.project}/myapp:${var.version}"
        resources {
          limits = { memory = "512Mi", cpu = "1" }
        }
      }
    }
  }
}
```

---

## Conceptos Relacionados

- [[GCP BigQuery]] - BigQuery
- [[GCP Pub Sub]] - Pub/Sub
- [[Docker Multi-Stage Builds]] - Docker
- [[Terraform Modules]] - IaC

---

*"Cloud Run: serverless without the limitations."*
