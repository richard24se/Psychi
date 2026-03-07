# Channels and Select 📡

> Comunicación segura entre goroutines usando channels.

---

## Channels Básicos

```go
package main

import "fmt"

func main() {
    // Channel sin buffer
    ch := make(chan string)

    go func() {
        ch <- "Hola desde goroutine"
    }()

    msg := <-ch
    fmt.Println(msg)
}
```

---

## Tipos de Channels

| Tipo | Sintaxis | Comportamiento |
|------|----------|----------------|
| **Unbuffered** | `make(chan T)` | Bloquea hasta que alguien recibe |
| **Buffered** | `make(chan T, N)` | Bloquea solo cuando buffer lleno |
| **Send-only** | `chan<- T` | Solo puede enviar |
| **Receive-only** | `<-chan T` | Solo puede recibir |

```go
// Buffered channel
ch := make(chan int, 3)
ch <- 1 // No bloquea
ch <- 2 // No bloquea
ch <- 3 // No bloquea
// ch <- 4 // ¡BLOQUEA! buffer lleno
```

---

## Dirección de Channels

```go
// Producer: solo envía
func producer(out chan<- int) {
    for i := 0; i < 10; i++ {
        out <- i
    }
    close(out)
}

// Consumer: solo recibe
func consumer(in <-chan int) {
    for val := range in {
        fmt.Println("Recibido:", val)
    }
}

func main() {
    ch := make(chan int, 5)
    go producer(ch)
    consumer(ch)
}
```

---

## Select Statement

```go
func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)

    go func() {
        time.Sleep(100 * time.Millisecond)
        ch1 <- "one"
    }()

    go func() {
        time.Sleep(200 * time.Millisecond)
        ch2 <- "two"
    }()

    // Select espera el primero que esté listo
    select {
    case msg1 := <-ch1:
        fmt.Println("Recibido de ch1:", msg1)
    case msg2 := <-ch2:
        fmt.Println("Recibido de ch2:", msg2)
    case <-time.After(500 * time.Millisecond):
        fmt.Println("Timeout!")
    }
}
```

---

## Select con Timeout y Done

```go
func worker(ctx context.Context, results chan<- int) {
    for i := 0; ; i++ {
        select {
        case <-ctx.Done():
            fmt.Println("Worker cancelado")
            return
        case results <- i:
            time.Sleep(100 * time.Millisecond)
        }
    }
}

func main() {
    ctx, cancel := context.WithTimeout(context.Background(), 1*time.Second)
    defer cancel()

    results := make(chan int)
    go worker(ctx, results)

    for {
        select {
        case <-ctx.Done():
            fmt.Println("Timeout alcanzado")
            return
        case r := <-results:
            fmt.Println("Resultado:", r)
        }
    }
}
```

---

## Fan-In Pattern

```go
func fanIn(channels ...<-chan string) <-chan string {
    merged := make(chan string)
    var wg sync.WaitGroup

    for _, ch := range channels {
        wg.Add(1)
        go func(c <-chan string) {
            defer wg.Done()
            for msg := range c {
                merged <- msg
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

## Errores Comunes

| Error | Qué pasa | Solución |
|-------|----------|----------|
| Enviar a channel cerrado | **Panic** | Verificar antes de enviar |
| Deadlock | Programa se congela | Asegurar producer/consumer |
| Goroutine leak | Goroutines colgadas | Usar `context.Cancel` |
| No cerrar channel | Consumer espera forever | `close(ch)` cuando termina producer |

---

## Conceptos Relacionados

- [[Goroutines Deep Dive]] - Goroutines
- [[Go Concurrency Patterns]] - Patrones avanzados
- [[Go Context Package]] - Cancelación
- [[Go Worker Pools]] - Workers
- [[Go Fundamentals]] - Fundamentos

---

*"Channels are Go's way of making concurrency safe and elegant."*
