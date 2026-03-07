# Web Vitals and Performance 📊

> Core Web Vitals y métricas de rendimiento web.

---

## Core Web Vitals

| Métrica | Qué Mide | Bueno | Malo |
|---------|---------|-------|------|
| **LCP** | Largest Contentful Paint | < 2.5s | > 4s |
| **INP** | Interaction to Next Paint | < 200ms | > 500ms |
| **CLS** | Cumulative Layout Shift | < 0.1 | > 0.25 |

---

## Optimizaciones

```html
<!-- Preload critical resources -->
<link rel="preload" href="/fonts/main.woff2" as="font" crossorigin>
<link rel="preconnect" href="https://api.example.com">

<!-- Lazy load images -->
<img src="hero.jpg" loading="lazy" width="800" height="600" alt="Hero">

<!-- Responsive images -->
<picture>
  <source media="(max-width: 768px)" srcset="small.webp">
  <img src="large.webp" alt="Product">
</picture>
```

---

## Bundle Optimization

```javascript
// Dynamic import
const Chart = dynamic(() => import('./Chart'), { loading: () => <Spinner /> });

// Tree shaking
import { debounce } from 'lodash-es';  // ✅ Tree-shakeable
// import _ from 'lodash';             // ❌ Imports everything
```

---

## Conceptos Relacionados

- [[React Performance]] - React
- [[NextJS Framework]] - Next.js
- [[CDN and Edge Computing]] - CDN

---

*"Performance is a feature."*
