# React Testing 🧪

> Testing de componentes React con Testing Library y Vitest.

---

## Component Testing

```tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { vi } from 'vitest';
import { UserProfile } from './UserProfile';

describe('UserProfile', () => {
  it('renders user name', () => {
    render(<UserProfile user={{ name: 'Richard', email: 'r@test.com' }} />);
    expect(screen.getByText('Richard')).toBeInTheDocument();
  });

  it('handles edit button click', async () => {
    const onEdit = vi.fn();
    render(<UserProfile user={mockUser} onEdit={onEdit} />);
    fireEvent.click(screen.getByRole('button', { name: /edit/i }));
    expect(onEdit).toHaveBeenCalledWith(mockUser.id);
  });

  it('shows loading state', () => {
    render(<UserProfile loading={true} />);
    expect(screen.getByTestId('spinner')).toBeInTheDocument();
  });
});
```

---

## Hook Testing

```tsx
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

test('increments counter', () => {
  const { result } = renderHook(() => useCounter(0));
  act(() => result.current.increment());
  expect(result.current.count).toBe(1);
});
```

---

## MSW (Mock Service Worker)

```tsx
import { rest } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  rest.get('/api/users', (req, res, ctx) =>
    res(ctx.json([{ id: 1, name: 'Richard' }]))
  )
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

---

## Conceptos Relacionados

- [[React Hooks Deep Dive]] - Hooks
- [[Django Testing]] - Backend tests
- [[Go Testing]] - Go testing

---

*"Test behavior, not implementation."*
