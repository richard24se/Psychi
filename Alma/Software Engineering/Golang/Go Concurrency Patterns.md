# Go Concurrency Patterns 🔀

> Patrones avanzados de concurrencia en Go.

---

## Pipeline Pattern

```go
func generator(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        for _, n := range nums {
            out <- n
        }
        close(out)
    }()
    return out
}

func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            out <- n * n
        }
        close(out)
    }()
    return out
}

func filter(in <-chan int, pred func(int) bool) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            if pred(n) {
                out <- n
            }
        }
        close(out)
    }()
    return out
}

func main() {
    // Pipeline: generar → cuadrado → filtrar pares
    nums := generator(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
    squared := square(nums)
    even := filter(squared, func(n int) bool { return n%2 == 0 })

    for result := range even {
        fmt.Println(result) // 4, 16, 36, 64, 100
    }
}
```

---

## Fan-Out / Fan-In

```go
func fanOut(in <-chan int, workers int) []<-chan int {
    channels := make([]<-chan int, workers)
    for i := 0; i < workers; i++ {
        channels[i] = processWorker(in)
    }
    return channels
}

func fanIn(channels []<-chan int) <-chan int {
    merged := make(chan int)
    var wg sync.WaitGroup
    for _, ch := range channels {
        wg.Add(1)
        go func(c <-chan int) {
            defer wg.Done()
            for v := range c {
                merged <- v
            }
        }(ch)
    }
    go func() {
        wg.Wait()
        close(merged)
    }()
    return merged
}
```

---

## Semaphore Pattern

```go
type Semaphore struct {
    sem chan struct{}
}

func NewSemaphore(max int) *Semaphore {
    return &Semaphore{sem: make(chan struct{}, max)}
}

func (s *Semaphore) Acquire() { s.sem <- struct{}{} }
func (s *Semaphore) Release() { <-s.sem }

func main() {
    sem := NewSemaphore(5) // Máximo 5 concurrentes
    var wg sync.WaitGroup

    for i := 0; i < 100; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            sem.Acquire()
            defer sem.Release()
            // Solo 5 goroutines ejecutan esto simultáneamente
            processRequest(id)
        }(i)
    }
    wg.Wait()
}
```

---

## Rate Limiter

```go
func rateLimiter() {
    // 1 request cada 200ms
    limiter := time.NewTicker(200 * time.Millisecond)
    defer limiter.Stop()

    requests := make(chan int, 5)
    for i := 1; i <= 5; i++ {
        requests <- i
    }
    close(requests)

    for req := range requests {
        <-limiter.C // Espera tick
        fmt.Println("Procesando request", req, time.Now())
    }
}
```

---

## Or-Done Pattern

```go
func orDone(done <-chan struct{}, c <-chan int) <-chan int {
    valStream := make(chan int)
    go func() {
        defer close(valStream)
        for {
            select {
            case <-done:
                return
            case v, ok := <-c:
                if !ok {
                    return
                }
                select {
                case valStream <- v:
                case <-done:
                }
            }
        }
    }()
    return valStream
}
```

---

## Resumen de Patrones

| Patrón | Uso | Cuándo |
|--------|-----|--------|
| **Pipeline** | Transformación en cadena | ETL, procesamiento de datos |
| **Fan-Out/In** | Paralelizar trabajo | APIs, scraping |
| **Semaphore** | Limitar concurrencia | Rate limiting, DB connections |
| **Rate Limiter** | Throttling | APIs externas |
| **Or-Done** | Cancelación limpia | Long-running processes |

---

## Conceptos Relacionados

- [[Goroutines Deep Dive]] - Goroutines
- [[Channels and Select]] - Channels
- [[Go Worker Pools]] - Workers
- [[Go Context Package]] - Context

---

*"Concurrency is not parallelism, but it enables parallelism."*
