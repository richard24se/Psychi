# TypeScript Basics 📘

> JavaScript con tipos estáticos.

---

## Tipos Básicos

```typescript
// Primitivos
let name: string = "John";
let age: number = 30;
let active: boolean = true;

// Arrays
let numbers: number[] = [1, 2, 3];
let names: Array<string> = ["a", "b"];

// Objetos
let user: { name: string; age: number } = {
    name: "John",
    age: 30
};
```

---

## Interfaces

```typescript
interface User {
    id: string;
    name: string;
    email: string;
    age?: number;  // Opcional
}

interface Repository<T> {
    get(id: string): Promise<T>;
    save(item: T): Promise<void>;
}

const userRepo: Repository<User> = {
    async get(id) { /* ... */ },
    async save(user) { /* ... */ }
};
```

---

## Types

```typescript
// Union types
type Status = "pending" | "active" | "cancelled";

// Intersection
type Admin = User & { role: "admin" };

// Template literal
type Endpoint = `/api/${string}`;

// Generics
type Response<T> = {
    data: T;
    error?: string;
};
```

---

## Functions

```typescript
function greet(name: string): string {
    return `Hello, ${name}`;
}

const add = (a: number, b: number): number => a + b;

// Async
async function fetchUser(id: string): Promise<User> {
    const response = await fetch(`/api/users/${id}`);
    return response.json();
}
```

---

## Conceptos Relacionados

- [[JavaScript Modern]] - JS Base
- [[Node.js]] - Backend
- [[React Fundamentals]] - Frontend
- [[Software Engineering]] - Índice

---

*"JavaScript that scales."*
