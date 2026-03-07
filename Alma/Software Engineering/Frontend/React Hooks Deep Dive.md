# React Hooks Deep Dive ⚛️

> React Hooks: useState, useEffect, useReducer, custom hooks.

---

## useState

```tsx
const [count, setCount] = useState(0);
const [user, setUser] = useState<User | null>(null);

// Functional update (prev state)
setCount(prev => prev + 1);

// Object state
setUser(prev => ({ ...prev, name: 'Richard' }));
```

---

## useEffect

```tsx
// Run on mount
useEffect(() => {
  fetchData();
}, []);

// Run when dependency changes
useEffect(() => {
  fetchUser(userId);
}, [userId]);

// Cleanup
useEffect(() => {
  const ws = new WebSocket(url);
  ws.onmessage = handleMessage;
  return () => ws.close();
}, [url]);
```

---

## useReducer

```tsx
type State = { count: number; loading: boolean };
type Action = { type: 'increment' } | { type: 'set_loading'; payload: boolean };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'increment': return { ...state, count: state.count + 1 };
    case 'set_loading': return { ...state, loading: action.payload };
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0, loading: false });
dispatch({ type: 'increment' });
```

---

## Custom Hooks

```tsx
function useFetch<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    const controller = new AbortController();
    fetch(url, { signal: controller.signal })
      .then(res => res.json())
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false));
    return () => controller.abort();
  }, [url]);

  return { data, loading, error };
}

// Usage
const { data, loading } = useFetch<User[]>('/api/users');
```

---

## Conceptos Relacionados

- [[React Performance]] - Performance
- [[TypeScript Best Practices]] - TypeScript
- [[React State Management]] - State

---

*"Hooks: React's functional revolution."*
