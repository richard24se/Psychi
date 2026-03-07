# React Performance ⚡

> Optimización de rendimiento en aplicaciones React.

---

## React.memo

```tsx
const ExpensiveList = React.memo(({ items }: { items: Item[] }) => {
  return items.map(item => <ItemCard key={item.id} item={item} />);
});
```

---

## useMemo y useCallback

```tsx
// useMemo: memoize computed value
const sortedItems = useMemo(() => 
  items.sort((a, b) => a.name.localeCompare(b.name)),
  [items]
);

// useCallback: memoize function reference
const handleClick = useCallback((id: string) => {
  setSelected(id);
}, []);
```

---

## Code Splitting

```tsx
const DashboardPage = React.lazy(() => import('./pages/Dashboard'));
const AdminPage = React.lazy(() => import('./pages/Admin'));

function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <Routes>
        <Route path="/dashboard" element={<DashboardPage />} />
        <Route path="/admin" element={<AdminPage />} />
      </Routes>
    </Suspense>
  );
}
```

---

## Virtual Lists

```tsx
import { useVirtualizer } from '@tanstack/react-virtual';

function LargeList({ items }: { items: Item[] }) {
  const parentRef = useRef<HTMLDivElement>(null);
  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50,
  });

  return (
    <div ref={parentRef} style={{ height: '500px', overflow: 'auto' }}>
      <div style={{ height: virtualizer.getTotalSize() }}>
        {virtualizer.getVirtualItems().map(row => (
          <div key={row.key} style={{ transform: `translateY(${row.start}px)` }}>
            {items[row.index].name}
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

## Conceptos Relacionados

- [[React Hooks Deep Dive]] - Hooks
- [[React State Management]] - State
- [[Web Vitals and Performance]] - Web Vitals

---

*"Measure first, optimize second."*
