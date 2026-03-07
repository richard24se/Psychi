# Goroutines Deep Dive 🔄

> Concurrencia ligera en Go: miles de goroutines con mínimo overhead.

---

## ¿Qué es una Goroutine?

Una goroutine es un hilo ligero gestionado por el runtime de Go, no por el OS.

| Comparación | OS Thread | Goroutine |
|-------------|-----------|-----------|
| **Stack inicial** | 1-8 MB | 2 KB |
| **Creación** | ~1ms | ~1μs |
| **Cambio contexto** | ~1-100μs | ~200ns |
| **Máximo práctico** | ~10K | ~1M+ |

---

## Sintaxis Básica

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func procesarTarea(id int) {
    fmt.Printf("Tarea %d iniciada\n", id)
    time.Sleep(100 * time.Millisecond)
    fmt.Printf("Tarea %d completada\n", id)
}

func main() {
    // Lanzar goroutine con "go"
    go procesarTarea(1)
    go procesarTarea(2)
    go procesarTarea(3)

    // Sin esto, main termina antes que las goroutines
    time.Sleep(500 * time.Millisecond)
}
```

---

## WaitGroup (Sincronización)

```go
func main() {
    var wg sync.WaitGroup

    for i := 1; i <= 10; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            procesarTarea(id)
        }(i)
    }

    wg.Wait() // Espera todas las goroutines
    fmt.Println("Todas las tareas completadas")
}
```

---

## Goroutine con Closure

```go
func main() {
    resultados := make([]string, 5)
    var wg sync.WaitGroup

    for i := 0; i < 5; i++ {
        wg.Add(1)
        go func(idx int) {
            defer wg.Done()
            resultados[idx] = fmt.Sprintf("Resultado %d", idx)
        }(i) // Pasar i como argumento evita race condition
    }

    wg.Wait()
    fmt.Println(resultados)
}
```

> [!WARNING]
> Siempre pasar variables del loop como argumento al closure para evitar race conditions.

---

## Mutex (Exclusión Mutua)

```go
type Contador struct {
    mu    sync.Mutex
    valor int
}

func (c *Contador) Incrementar() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.valor++
}

func (c *Contador) Valor() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.valor
}

func main() {
    c := &Contador{}
    var wg sync.WaitGroup

    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            c.Incrementar()
        }()
    }

    wg.Wait()
    fmt.Println("Valor:", c.Valor()) // Siempre 1000
}
```

---

## RWMutex (Lecturas Concurrentes)

```go
type Cache struct {
    mu    sync.RWMutex
    datos map[string]string
}

func (c *Cache) Get(key string) (string, bool) {
    c.mu.RLock() // Múltiples lectores simultáneos
    defer c.mu.RUnlock()
    val, ok := c.datos[key]
    return val, ok
}

func (c *Cache) Set(key, value string) {
    c.mu.Lock() // Exclusivo para escritura
    defer c.mu.Unlock()
    c.datos[key] = value
}
```

---

## Errgroup (Goroutines con Errores)

```go
import "golang.org/x/sync/errgroup"

func main() {
    g := new(errgroup.Group)

    urls := []string{
        "https://api.example.com/users",
        "https://api.example.com/orders",
        "https://api.example.com/products",
    }

    for _, url := range urls {
        url := url // Capture
        g.Go(func() error {
            resp, err := http.Get(url)
            if err != nil {
                return fmt.Errorf("error fetching %s: %w", url, err)
            }
            defer resp.Body.Close()
            return nil
        })
    }

    if err := g.Wait(); err != nil {
        fmt.Println("Error:", err)
    }
}
```

---

## Race Detector

```bash
# Detectar race conditions
go run -race main.go
go test -race ./...
```

---

## Patrones Comunes

| Patrón | Uso |
|--------|-----|
| **Fan-Out** | Lanzar N goroutines para N tareas |
| **Fan-In** | Recolectar resultados de múltiples goroutines |
| **Worker Pool** | N workers procesando canal compartido |
| **Pipeline** | Cadena de goroutines conectadas por channels |

---

## Conceptos Relacionados

- [[Channels and Select]] - Comunicación entre goroutines
- [[Go Concurrency Patterns]] - Patrones avanzados
- [[Go Worker Pools]] - Pool de workers
- [[Go Context Package]] - Cancelación y timeouts
- [[Go Fundamentals]] - Fundamentos

---

*"Don't communicate by sharing memory; share memory by communicating."*
