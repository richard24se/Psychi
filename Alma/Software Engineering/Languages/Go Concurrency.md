# Go Concurrency 🔄

> Goroutines y channels para paralelismo.

---

## Goroutines

```go
package main

import (
    "fmt"
    "time"
)

func worker(id int) {
    fmt.Printf("Worker %d starting\n", id)
    time.Sleep(time.Second)
    fmt.Printf("Worker %d done\n", id)
}

func main() {
    // Lanzar goroutines
    for i := 1; i <= 5; i++ {
        go worker(i)
    }
    
    time.Sleep(2 * time.Second)
}
```

---

## Channels

```go
func main() {
    // Channel sin buffer
    ch := make(chan string)
    
    go func() {
        ch <- "Hello"
    }()
    
    msg := <-ch
    fmt.Println(msg)
    
    // Channel con buffer
    buffered := make(chan int, 3)
    buffered <- 1
    buffered <- 2
    buffered <- 3
}
```

---

## Select

```go
func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)
    
    go func() {
        time.Sleep(1 * time.Second)
        ch1 <- "one"
    }()
    
    go func() {
        time.Sleep(2 * time.Second)
        ch2 <- "two"
    }()
    
    for i := 0; i < 2; i++ {
        select {
        case msg1 := <-ch1:
            fmt.Println(msg1)
        case msg2 := <-ch2:
            fmt.Println(msg2)
        }
    }
}
```

---

## WaitGroup

```go
import "sync"

func main() {
    var wg sync.WaitGroup
    
    for i := 1; i <= 5; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            worker(id)
        }(i)
    }
    
    wg.Wait()
}
```

---

## Conceptos Relacionados

- [[Go Basics]] - Fundamentos
- [[Go Channels]] - Channels
- [[AsyncIO Deep Dive]] - Python async
- [[Software Engineering]] - Índice

---

*"Don't communicate by sharing memory; share memory by communicating."*
