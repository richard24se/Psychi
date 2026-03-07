# React State Management 🔄

> Gestión de estado en React: Context, Zustand, Redux Toolkit.

---

## React Context

```tsx
const AuthContext = createContext<AuthContextType | null>(null);

function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const login = async (credentials: Credentials) => { /* ... */ };
  const logout = () => setUser(null);

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error('useAuth must be inside AuthProvider');
  return ctx;
}
```

---

## Zustand (Recommended)

```tsx
import { create } from 'zustand';

interface CartStore {
  items: CartItem[];
  addItem: (item: CartItem) => void;
  removeItem: (id: string) => void;
  total: () => number;
}

const useCartStore = create<CartStore>((set, get) => ({
  items: [],
  addItem: (item) => set(state => ({ items: [...state.items, item] })),
  removeItem: (id) => set(state => ({ items: state.items.filter(i => i.id !== id) })),
  total: () => get().items.reduce((sum, i) => sum + i.price, 0),
}));

// Usage
function Cart() {
  const { items, removeItem, total } = useCartStore();
  return <div>{items.map(i => <CartItem key={i.id} item={i} />)}</div>;
}
```

---

## Cuándo Usar Qué

| Solución | Complejidad | Cuándo |
|----------|-----------|--------|
| useState | Simple | Estado local |
| Context | Baja | Theme, auth, locale |
| Zustand | Media | Global state |
| Redux TK | Alta | State complejo, middleware |
| React Query | Server state | API data + cache |

---

## Conceptos Relacionados

- [[React Hooks Deep Dive]] - Hooks
- [[React Performance]] - Performance
- [[TypeScript Best Practices]] - TypeScript

---

*"The best state management is the simplest one that works."*
