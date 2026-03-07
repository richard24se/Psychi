# Go Worker Pools 👷

> Patrón de pool de workers para procesamiento concurrente controlado.

---

## Worker Pool Básico

```go
func worker(id int, jobs <-chan int, results chan<- int) {
    for job := range jobs {
        fmt.Printf("Worker %d processing job %d\n", id, job)
        time.Sleep(time.Second) // Simular trabajo
        results <- job * 2
    }
}

func main() {
    const numJobs = 100
    const numWorkers = 5

    jobs := make(chan int, numJobs)
    results := make(chan int, numJobs)

    // Lanzar workers
    for w := 1; w <= numWorkers; w++ {
        go worker(w, jobs, results)
    }

    // Enviar jobs
    for j := 1; j <= numJobs; j++ {
        jobs <- j
    }
    close(jobs)

    // Recolectar resultados
    for r := 1; r <= numJobs; r++ {
        <-results
    }
}
```

---

## Worker Pool Genérico

```go
type Job[T any, R any] struct {
    ID    int
    Input T
}

type Result[R any] struct {
    JobID  int
    Output R
    Err    error
}

type Pool[T any, R any] struct {
    workers int
    jobs    chan Job[T, R]
    results chan Result[R]
    process func(T) (R, error)
}

func NewPool[T any, R any](workers int, process func(T) (R, error)) *Pool[T, R] {
    return &Pool[T, R]{
        workers: workers,
        jobs:    make(chan Job[T, R], workers*2),
        results: make(chan Result[R], workers*2),
        process: process,
    }
}

func (p *Pool[T, R]) Start(ctx context.Context) {
    var wg sync.WaitGroup
    for i := 0; i < p.workers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for {
                select {
                case <-ctx.Done():
                    return
                case job, ok := <-p.jobs:
                    if !ok {
                        return
                    }
                    output, err := p.process(job.Input)
                    p.results <- Result[R]{JobID: job.ID, Output: output, Err: err}
                }
            }
        }()
    }
    go func() {
        wg.Wait()
        close(p.results)
    }()
}
```

---

## Pool con Context y Errgroup

```go
func processURLs(ctx context.Context, urls []string, maxWorkers int) ([]string, error) {
    g, ctx := errgroup.WithContext(ctx)
    g.SetLimit(maxWorkers) // Limitar concurrencia

    results := make([]string, len(urls))
    var mu sync.Mutex

    for i, url := range urls {
        i, url := i, url
        g.Go(func() error {
            body, err := fetchURL(ctx, url)
            if err != nil {
                return err
            }
            mu.Lock()
            results[i] = body
            mu.Unlock()
            return nil
        })
    }

    if err := g.Wait(); err != nil {
        return nil, err
    }
    return results, nil
}
```

---

## Cuándo Usar

| Escenario | Workers | Buffer |
|-----------|---------|--------|
| API requests | 10-50 | 2x workers |
| File processing | CPU cores | 1x workers |
| DB operations | Pool size DB | 1x workers |
| Heavy computation | `runtime.NumCPU()` | Mínimo |

---

## Conceptos Relacionados

- [[Goroutines Deep Dive]] - Goroutines
- [[Channels and Select]] - Channels
- [[Go Concurrency Patterns]] - Patrones
- [[Go Context Package]] - Cancelación

---

*"Worker pools are Go's elegant answer to bounded concurrency."*
