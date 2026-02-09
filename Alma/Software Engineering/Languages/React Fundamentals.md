# React Fundamentals ⚛️

> Librería para UIs declarativas.

---

## Componentes

```jsx
// Functional component
function Welcome({ name }) {
    return <h1>Hello, {name}</h1>;
}

// Arrow function
const Button = ({ onClick, children }) => (
    <button onClick={onClick} className="btn">
        {children}
    </button>
);

// Uso
<Welcome name="John" />
<Button onClick={() => alert('Clicked!')}>Click me</Button>
```

---

## useState

```jsx
import { useState } from 'react';

function Counter() {
    const [count, setCount] = useState(0);
    
    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>
        </div>
    );
}
```

---

## useEffect

```jsx
import { useState, useEffect } from 'react';

function UserList() {
    const [users, setUsers] = useState([]);
    const [loading, setLoading] = useState(true);
    
    useEffect(() => {
        fetch('/api/users')
            .then(res => res.json())
            .then(data => {
                setUsers(data);
                setLoading(false);
            });
    }, []); // Empty deps = run once
    
    if (loading) return <p>Loading...</p>;
    
    return (
        <ul>
            {users.map(user => (
                <li key={user.id}>{user.name}</li>
            ))}
        </ul>
    );
}
```

---

## Custom Hooks

```jsx
function useFetch(url) {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(true);
    
    useEffect(() => {
        fetch(url)
            .then(res => res.json())
            .then(setData)
            .finally(() => setLoading(false));
    }, [url]);
    
    return { data, loading };
}

// Uso
const { data, loading } = useFetch('/api/users');
```

---

## Conceptos Relacionados

- [[TypeScript Basics]] - Tipos
- [[Vue.js Fundamentals]] - Alternativa
- [[Next.js]] - React framework
- [[Software Engineering]] - Índice

---

*"Declarative UIs with components."*
