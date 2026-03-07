# CSS Modern Techniques 🎨

> Técnicas modernas de CSS: Grid, Flexbox, Custom Properties, Container Queries.

---

## CSS Grid

```css
.dashboard {
  display: grid;
  grid-template-columns: 250px 1fr 300px;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "sidebar header aside"
    "sidebar main aside"
    "sidebar footer aside";
  gap: 1rem;
  min-height: 100vh;
}

.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
```

---

## Container Queries

```css
.card-container { container-type: inline-size; }

@container (min-width: 400px) {
  .card { display: flex; gap: 1rem; }
}

@container (max-width: 399px) {
  .card { display: block; }
}
```

---

## Custom Properties (Variables)

```css
:root {
  --color-primary: hsl(220, 90%, 56%);
  --color-surface: hsl(220, 20%, 98%);
  --radius: 0.5rem;
  --shadow: 0 2px 8px hsl(0 0% 0% / 0.1);
}

[data-theme="dark"] {
  --color-primary: hsl(220, 90%, 70%);
  --color-surface: hsl(220, 20%, 12%);
}

.card {
  background: var(--color-surface);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
}
```

---

## Conceptos Relacionados

- [[React Performance]] - Performance
- [[Web Vitals and Performance]] - Web Vitals
- [[NextJS Framework]] - Next.js styling

---

*"Modern CSS is incredibly powerful."*
