# System Design Interview 🏗️

> Guía para diseño de sistemas: patrones, estimaciones, trade-offs.

---

## Framework

```
1. Clarify Requirements (5 min)
2. High-Level Design (10 min)
3. Deep Dive (15 min)
4. Bottlenecks & Trade-offs (5 min)
```

---

## Back-of-Envelope Estimates

| Metric | Value |
|--------|-------|
| 1 day | 86,400 seconds |
| 1 million req/day | ~12 req/sec |
| 1 billion req/day | ~12K req/sec |
| 1 KB * 1M users | 1 GB |
| 1 MB * 1M users | 1 TB |

---

## Common Designs

| System | Key Components |
|--------|---------------|
| URL Shortener | Hash, DB, Cache, Redirect |
| Chat System | WebSocket, Message Queue, Presence |
| News Feed | Fan-out, Cache, Ranking |
| Rate Limiter | Token Bucket, Redis |
| Notification | Priority Queue, Templates, Channels |
| File Storage | Chunking, Dedup, CDN |
| Search Engine | Inverted Index, Ranking, Cache |

---

## Conceptos Relacionados

- [[Cloud Architecture Patterns]] - Cloud patterns
- [[Database Comparison Guide]] - Database selection
- [[Load Balancing Patterns]] - Load balancing

---

*"System design: think big, start small."*
