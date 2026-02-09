# Go Basics 🐹

> Lenguaje compilado de alto rendimiento para sistemas concurrentes.

---

## Hello World

```go
// main.go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

```bash
go run main.go
go build -o app main.go
```

---

## Tipos y Estructuras

```go
// types.go
package main

import "fmt"

// Struct
type User struct {
    ID    int
    Name  string
    Email string
}

// Método
func (u *User) String() string {
    return fmt.Sprintf("User{ID: %d, Name: %s}", u.ID, u.Name)
}

// Interface
type Repository interface {
    FindByID(id int) (*User, error)
    Save(user *User) error
}

func main() {
    user := User{
        ID:    1,
        Name:  "Richard",
        Email: "richard@example.com",
    }
    
    fmt.Println(user.String())
}
```

---

## Goroutines y Channels

```go
// concurrency.go
package main

import (
    "fmt"
    "sync"
    "time"
)

func worker(id int, jobs <-chan int, results chan<- int) {
    for j := range jobs {
        fmt.Printf("Worker %d processing job %d\n", id, j)
        time.Sleep(time.Second)
        results <- j * 2
    }
}

func main() {
    jobs := make(chan int, 100)
    results := make(chan int, 100)
    
    // Lanzar 3 workers
    for w := 1; w <= 3; w++ {
        go worker(w, jobs, results)
    }
    
    // Enviar 9 jobs
    for j := 1; j <= 9; j++ {
        jobs <- j
    }
    close(jobs)
    
    // Recoger resultados
    for a := 1; a <= 9; a++ {
        <-results
    }
}


// Con WaitGroup
func parallelProcess() {
    var wg sync.WaitGroup
    
    for i := 0; i < 5; i++ {
        wg.Add(1)
        go func(n int) {
            defer wg.Done()
            fmt.Printf("Processing %d\n", n)
        }(i)
    }
    
    wg.Wait()
    fmt.Println("All done")
}
```

---

## HTTP Server

```go
// server.go
package main

import (
    "encoding/json"
    "log"
    "net/http"
)

type Response struct {
    Message string `json:"message"`
    Status  int    `json:"status"`
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
    resp := Response{Message: "healthy", Status: 200}
    
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(resp)
}

func main() {
    http.HandleFunc("/health", healthHandler)
    
    log.Println("Server starting on :8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

---

## Error Handling

```go
// errors.go
package main

import (
    "errors"
    "fmt"
)

var ErrNotFound = errors.New("not found")

func findUser(id int) (*User, error) {
    if id <= 0 {
        return nil, fmt.Errorf("invalid id: %d", id)
    }
    
    if id > 100 {
        return nil, ErrNotFound
    }
    
    return &User{ID: id, Name: "User"}, nil
}

func main() {
    user, err := findUser(999)
    if err != nil {
        if errors.Is(err, ErrNotFound) {
            fmt.Println("User not found")
            return
        }
        fmt.Printf("Error: %v\n", err)
        return
    }
    
    fmt.Printf("Found: %+v\n", user)
}
```

---

## Conceptos Relacionados

- [[Go Concurrency]] - Goroutines avanzado
- [[Go Web Services]] - APIs en Go
- [[High-Performance Python]] - Comparación
- [[Software Engineering]] - Índice principal

---

*"Go: Simple, reliable, efficient software."*
