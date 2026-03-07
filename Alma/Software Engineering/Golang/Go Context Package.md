# Go Context Package 🎯

> Cancelación, timeouts y valores de request en Go.

---

## ¿Qué es Context?

Context propaga señales de cancelación, deadlines y valores a través de la cadena de llamadas.

```go
import "context"

// Crear contexts
ctx := context.Background()      // Root context
ctx := context.TODO()            // Placeholder

// Con cancelación
ctx, cancel := context.WithCancel(parent)
defer cancel()

// Con timeout
ctx, cancel := context.WithTimeout(parent, 5*time.Second)
defer cancel()

// Con deadline
ctx, cancel := context.WithDeadline(parent, time.Now().Add(10*time.Second))
defer cancel()

// Con valor
ctx = context.WithValue(parent, "user_id", 123)
```

---

## Timeout en HTTP

```go
func fetchAPI(ctx context.Context, url string) ([]byte, error) {
    req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
    if err != nil {
        return nil, err
    }

    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()

    return io.ReadAll(resp.Body)
}

func main() {
    ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
    defer cancel()

    data, err := fetchAPI(ctx, "https://api.example.com/data")
    if errors.Is(err, context.DeadlineExceeded) {
        log.Println("Request timeout!")
    }
}
```

---

## Cancelación en Goroutines

```go
func worker(ctx context.Context, id int, results chan<- string) {
    for {
        select {
        case <-ctx.Done():
            fmt.Printf("Worker %d cancelled: %v\n", id, ctx.Err())
            return
        default:
            result := doWork(id)
            select {
            case results <- result:
            case <-ctx.Done():
                return
            }
        }
    }
}

func main() {
    ctx, cancel := context.WithCancel(context.Background())
    results := make(chan string, 10)

    for i := 0; i < 5; i++ {
        go worker(ctx, i, results)
    }

    time.Sleep(2 * time.Second)
    cancel() // Cancela TODOS los workers
}
```

---

## Context en HTTP Middleware

```go
func RequestIDMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        requestID := uuid.New().String()
        ctx := context.WithValue(c.Request.Context(), "request_id", requestID)
        c.Request = c.Request.WithContext(ctx)
        c.Header("X-Request-ID", requestID)
        c.Next()
    }
}
```

---

## Best Practices

| Práctica | Descripción |
|----------|-------------|
| Primer parámetro | `ctx context.Context` siempre primero |
| No almacenar en structs | Pasar como argumento |
| `defer cancel()` | Siempre cancelar para liberar recursos |
| No usar Values para datos requeridos | Solo metadata (request ID, auth) |

---

## Conceptos Relacionados

- [[Goroutines Deep Dive]] - Goroutines
- [[Go HTTP Server]] - HTTP con context
- [[Go Concurrency Patterns]] - Patrones
- [[Go Error Handling]] - Errores de context

---

*"Context carries deadlines, cancellation signals, and values across API boundaries."*
