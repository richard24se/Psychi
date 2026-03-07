# CDN and Edge Computing 🌍

> Content Delivery Networks y edge computing.

---

## CDN

```
User → Nearest Edge → Cache Hit? → Serve
                          ↓ Miss
                     Origin Server → Cache → Serve
```

---

## Providers

| CDN | Features |
|-----|----------|
| CloudFlare | WAF, DDoS, Workers |
| AWS CloudFront | S3 integration, Lambda@Edge |
| GCP Cloud CDN | GCE integration |
| Fastly | Real-time purge, VCL |
| Akamai | Enterprise, largest network |

---

## Cache Headers

```
Cache-Control: public, max-age=31536000    # Static assets (1yr)
Cache-Control: no-cache                     # Always revalidate
Cache-Control: no-store                     # Never cache
ETag: "abc123"                              # Conditional request
```

---

## Edge Functions

```javascript
// Cloudflare Worker
export default {
  async fetch(request) {
    const country = request.cf?.country || 'US';
    if (country === 'PE') {
      return Response.redirect('https://pe.example.com');
    }
    return fetch(request);
  }
};
```

---

## Conceptos Relacionados

- [[Web Vitals and Performance]] - Performance
- [[Nginx Configuration]] - Nginx
- [[AWS Services Overview]] - CloudFront

---

*"Serve content from the edge, not the origin."*
