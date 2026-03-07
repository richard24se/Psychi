# NextJS Framework 🔺

> Next.js: React framework para producción con SSR y SSG.

---

## App Router (Next.js 14+)

```
app/
├── layout.tsx          # Root layout
├── page.tsx            # Home page
├── loading.tsx         # Loading UI
├── error.tsx           # Error boundary
├── api/
│   └── users/route.ts  # API route
├── dashboard/
│   ├── page.tsx         # /dashboard
│   └── [id]/page.tsx    # /dashboard/:id
└── (auth)/
    ├── login/page.tsx   # /login
    └── register/page.tsx
```

---

## Server Components (default)

```tsx
// app/users/page.tsx (Server Component)
async function UsersPage() {
  const users = await fetch('https://api.example.com/users').then(r => r.json());
  return <UserList users={users} />;
}

// Client component (interactive)
'use client';
function SearchBar() {
  const [query, setQuery] = useState('');
  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```

---

## API Routes

```tsx
// app/api/users/route.ts
import { NextResponse } from 'next/server';

export async function GET() {
  const users = await db.user.findMany();
  return NextResponse.json(users);
}

export async function POST(request: Request) {
  const body = await request.json();
  const user = await db.user.create({ data: body });
  return NextResponse.json(user, { status: 201 });
}
```

---

## Conceptos Relacionados

- [[React Hooks Deep Dive]] - React
- [[TypeScript Best Practices]] - TypeScript
- [[React State Management]] - State

---

*"Next.js: the React framework for the web."*
