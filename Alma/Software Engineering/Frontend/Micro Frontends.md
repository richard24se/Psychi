# Micro Frontends 🏗️

> Arquitectura de micro frontends: Module Federation, iframes, Web Components.

---

## Module Federation (Webpack 5)

```javascript
// Remote app (header)
new ModuleFederationPlugin({
  name: 'header',
  filename: 'remoteEntry.js',
  exposes: { './Header': './src/Header' },
})

// Host app
new ModuleFederationPlugin({
  name: 'shell',
  remotes: { header: 'header@http://localhost:3001/remoteEntry.js' },
})

// Usage in host
const Header = React.lazy(() => import('header/Header'));
```

---

## Estrategias

| Estrategia | Pros | Contras |
|-----------|------|---------|
| Module Federation | Shared deps, fast | Webpack only |
| iframes | Full isolation | Performance, UX |
| Web Components | Standard | Bundle size |
| Route-based | Simple | No shared state |

---

## Conceptos Relacionados

- [[React Performance]] - Performance
- [[NextJS Framework]] - Next.js
- [[Cloud Architecture Patterns]] - Microservices

---

*"Micro frontends: scale your frontend teams."*
