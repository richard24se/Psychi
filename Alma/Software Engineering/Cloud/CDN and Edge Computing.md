# CDN and Edge Computing 🌍

> Content Delivery Networks y procesamiento en el edge.

---

## CloudFront (AWS)

```hcl
resource "aws_cloudfront_distribution" "cdn" {
  origin {
    domain_name = aws_s3_bucket.static.bucket_regional_domain_name
    origin_id   = "s3-static"
  }

  default_cache_behavior {
    allowed_methods  = ["GET", "HEAD"]
    cached_methods   = ["GET", "HEAD"]
    target_origin_id = "s3-static"
    viewer_protocol_policy = "redirect-to-https"
    
    forwarded_values {
      query_string = false
      cookies { forward = "none" }
    }
    
    min_ttl     = 0
    default_ttl = 86400
    max_ttl     = 31536000
  }
}
```

---

## Cloud CDN (GCP)

```bash
gcloud compute backend-buckets create static-bucket \
  --gcs-bucket-name=my-static-assets \
  --enable-cdn
```

---

## Edge Functions

| Provider | Servicio | Runtime |
|----------|---------|---------|
| AWS | Lambda@Edge | Node.js, Python |
| Cloudflare | Workers | V8 (JS, WASM) |
| Vercel | Edge Functions | V8 |
| GCP | Cloud CDN | Config-based |

---

## Conceptos Relacionados

- [[AWS S3 and Storage]] - S3 origin
- [[Nginx Configuration]] - Caching
- [[Cloud Architecture Patterns]] - Patterns

---

*"Serve content from 200+ locations worldwide."*
