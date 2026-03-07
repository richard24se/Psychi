# Go Error Handling ⚠️

> Manejo de errores explícito y robusto en Go.

---

## Filosofía Go

Go no tiene excepciones. Los errores son valores que se retornan explícitamente.

```go
result, err := doSomething()
if err != nil {
    // Manejar error
    return fmt.Errorf("failed to do something: %w", err)
}
// Usar result
```

---

## Crear Errores

```go
import "errors"

// Error simple
err := errors.New("algo salió mal")

// Error con formato
err := fmt.Errorf("usuario %d no encontrado", userID)

// Error wrapping (Go 1.13+)
err := fmt.Errorf("al buscar usuario: %w", originalErr)
```

---

## Custom Errors

```go
type NotFoundError struct {
    Entity string
    ID     int
}

func (e *NotFoundError) Error() string {
    return fmt.Sprintf("%s con ID %d no encontrado", e.Entity, e.ID)
}

func GetUser(id int) (*User, error) {
    user, exists := db[id]
    if !exists {
        return nil, &NotFoundError{Entity: "Usuario", ID: id}
    }
    return user, nil
}
```

---

## Error Wrapping y Unwrapping

```go
// Wrap
func GetUserOrders(userID int) ([]Order, error) {
    user, err := GetUser(userID)
    if err != nil {
        return nil, fmt.Errorf("GetUserOrders: %w", err)
    }
    orders, err := fetchOrders(user)
    if err != nil {
        return nil, fmt.Errorf("GetUserOrders fetch: %w", err)
    }
    return orders, nil
}

// Unwrap y check
func main() {
    _, err := GetUserOrders(999)
    
    // errors.Is - chequea en cadena de wrapping
    if errors.Is(err, sql.ErrNoRows) {
        fmt.Println("No hay registros")
    }

    // errors.As - extrae tipo específico
    var notFound *NotFoundError
    if errors.As(err, &notFound) {
        fmt.Printf("No encontrado: %s ID %d\n", notFound.Entity, notFound.ID)
    }
}
```

---

## Sentinel Errors

```go
var (
    ErrNotFound     = errors.New("not found")
    ErrUnauthorized = errors.New("unauthorized")
    ErrConflict     = errors.New("conflict")
)

func GetItem(id string) (*Item, error) {
    item := db.Find(id)
    if item == nil {
        return nil, ErrNotFound
    }
    return item, nil
}

// Uso
_, err := GetItem("abc")
if errors.Is(err, ErrNotFound) {
    // 404
}
```

---

## Panic y Recover

```go
// Panic: solo para errores irrecuperables
func mustParseConfig(path string) Config {
    data, err := os.ReadFile(path)
    if err != nil {
        panic(fmt.Sprintf("config file required: %v", err))
    }
    var cfg Config
    if err := json.Unmarshal(data, &cfg); err != nil {
        panic(fmt.Sprintf("invalid config: %v", err))
    }
    return cfg
}

// Recover: atrapar panics (en middleware/handlers)
func safeHandler(next http.HandlerFunc) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if err := recover(); err != nil {
                log.Printf("Panic recovered: %v", err)
                http.Error(w, "Internal Server Error", 500)
            }
        }()
        next(w, r)
    }
}
```

> [!CAUTION]
> Usar `panic` solo para errores que no deberían ocurrir nunca. Para errores esperados, siempre retornar `error`.

---

## Best Practices

| Práctica | Ejemplo |
|----------|---------|
| Siempre check `err != nil` | `if err != nil { return err }` |
| Wrap con contexto | `fmt.Errorf("creating user: %w", err)` |
| Sentinel para tipos conocidos | `var ErrNotFound = errors.New(...)` |
| Custom para datos extra | `type ValidationError struct{...}` |
| No ignorar errores | ❌ `result, _ := fn()` |

---

## Conceptos Relacionados

- [[Go Fundamentals]] - Fundamentos
- [[Go Interfaces]] - Error interface
- [[Go HTTP Server]] - Error handling en HTTP
- [[Go Testing]] - Testing de errores

---

*"Errors are values. Don't just check errors, handle them gracefully."*
