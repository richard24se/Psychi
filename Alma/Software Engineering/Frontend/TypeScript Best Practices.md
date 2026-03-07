# TypeScript Best Practices 📘

> TypeScript patterns y best practices para proyectos robustos.

---

## Tipos Útiles

```typescript
// Utility types
type Partial<T> = { [P in keyof T]?: T[P] };
type Required<T> = { [P in keyof T]-?: T[P] };
type Readonly<T> = { readonly [P in keyof T]: T[P] };
type Pick<T, K extends keyof T> = { [P in K]: T[P] };
type Omit<T, K extends keyof T> = Pick<T, Exclude<keyof T, K>>;
type Record<K extends string, V> = { [P in K]: V };

// Usage
interface User { id: number; name: string; email: string; role: string }
type CreateUser = Omit<User, 'id'>;
type UpdateUser = Partial<Omit<User, 'id'>>;
```

---

## Discriminated Unions

```typescript
type Result<T> = 
  | { success: true; data: T }
  | { success: false; error: string };

function handleResult(result: Result<User>) {
  if (result.success) {
    console.log(result.data.name);  // TypeScript knows data exists
  } else {
    console.error(result.error);     // TypeScript knows error exists
  }
}
```

---

## Type Guards

```typescript
function isUser(obj: unknown): obj is User {
  return typeof obj === 'object' && obj !== null && 'email' in obj;
}

// Zod validation
import { z } from 'zod';

const UserSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
  age: z.number().min(0).optional(),
});

type User = z.infer<typeof UserSchema>;
const user = UserSchema.parse(data);  // Throws on invalid
```

---

## Generics

```typescript
async function fetchApi<T>(url: string): Promise<T> {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json() as Promise<T>;
}

const users = await fetchApi<User[]>('/api/users');
```

---

## Conceptos Relacionados

- [[React Hooks Deep Dive]] - React + TS
- [[React State Management]] - State
- [[NextJS Framework]] - Next.js

---

*"TypeScript: JavaScript that scales."*
