# Design Systems 🎨

> Diseño sistemático: tokens, componentes, documentación.

---

## Design Tokens

```css
:root {
  /* Spacing */
  --space-xs: 0.25rem;
  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 1.5rem;
  --space-xl: 2rem;

  /* Typography */
  --font-family: 'Inter', system-ui, sans-serif;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;

  /* Colors */
  --color-primary-50: hsl(220, 90%, 96%);
  --color-primary-500: hsl(220, 90%, 56%);
  --color-primary-900: hsl(220, 90%, 20%);
}
```

---

## Component API Design

```tsx
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'ghost' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  loading?: boolean;
  disabled?: boolean;
  leftIcon?: React.ReactNode;
  children: React.ReactNode;
  onClick?: () => void;
}

function Button({ variant = 'primary', size = 'md', loading, children, ...props }: ButtonProps) {
  return (
    <button className={`btn btn-${variant} btn-${size}`} disabled={loading} {...props}>
      {loading ? <Spinner size="sm" /> : children}
    </button>
  );
}
```

---

## Storybook

```tsx
import type { Meta, StoryObj } from '@storybook/react';

const meta: Meta<typeof Button> = {
  component: Button,
  argTypes: { variant: { control: 'select', options: ['primary', 'secondary'] } },
};

export const Primary: StoryObj<typeof Button> = {
  args: { children: 'Click me', variant: 'primary' },
};
```

---

## Conceptos Relacionados

- [[CSS Modern Techniques]] - CSS
- [[React Hooks Deep Dive]] - React
- [[Accessibility a11y]] - a11y

---

*"Design systems: consistency at scale."*
