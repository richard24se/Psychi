# Accessibility (a11y) ♿

> Accesibilidad web: WCAG, ARIA, y best practices.

---

## WCAG Principios (POUR)

| Principio | Descripción |
|-----------|-------------|
| **Perceivable** | Contenido perceptible por todos |
| **Operable** | Navegable por teclado, tiempo suficiente |
| **Understandable** | Contenido comprensible |
| **Robust** | Compatible con tecnologías asistivas |

---

## ARIA

```html
<!-- Roles -->
<nav role="navigation" aria-label="Main navigation">
<div role="alert">Error: invalid email</div>

<!-- States -->
<button aria-expanded="false" aria-controls="menu">Menu</button>
<div id="menu" aria-hidden="true">...</div>

<!-- Live regions -->
<div aria-live="polite">3 results found</div>
```

---

## Checklist

- [ ] Todas las imágenes tienen `alt` text
- [ ] Formularios con `label` asociados
- [ ] Color contrast ratio ≥ 4.5:1
- [ ] Navegación completa con teclado
- [ ] Focus visible en todos los elementos
- [ ] Skip to main content link
- [ ] Headings en orden jerárquico

---

## Conceptos Relacionados

- [[CSS Modern Techniques]] - CSS
- [[React Hooks Deep Dive]] - React
- [[Web Vitals and Performance]] - Performance

---

*"Accessibility is not a feature, it's a requirement."*
