# Go Memory Model 🧠

> Cómo Go gestiona la memoria: stack, heap, escape analysis y GC.

---

## Stack vs Heap

| Aspecto | Stack | Heap |
|---------|-------|------|
| **Velocidad** | Muy rápida | Más lenta |
| **Tamaño** | Pequeño (goroutine) | Grande |
| **Gestión** | Automática (LIFO) | GC |
| **Escape** | Variables locales | Variables que escapan |

---

## Escape Analysis

```go
// Stack (no escapa)
func addLocal() int {
    x := 42
    return x // Copia del valor
}

// Heap (escapa)
func addHeap() *int {
    x := 42
    return &x // Puntero = escapa al heap
}

// Ver escape analysis
// go build -gcflags="-m" main.go
```

```bash
go build -gcflags="-m" ./...
# ./main.go:5:2: x escapes to heap
```

---

## Garbage Collector

Go usa GC concurrent, tri-color mark-and-sweep.

```go
import "runtime"

func main() {
    // Estadísticas de memoria
    var m runtime.MemStats
    runtime.ReadMemStats(&m)
    
    fmt.Printf("Alloc: %d MB\n", m.Alloc/1024/1024)
    fmt.Printf("TotalAlloc: %d MB\n", m.TotalAlloc/1024/1024)
    fmt.Printf("Sys: %d MB\n", m.Sys/1024/1024)
    fmt.Printf("NumGC: %d\n", m.NumGC)

    // Forzar GC
    runtime.GC()

    // Configurar GC
    debug.SetGCPercent(100) // Default: 100
}
```

---

## Optimizaciones de Memoria

```go
// 1. Pre-allocar slices
datos := make([]int, 0, 10000) // cap conocido

// 2. Reusar buffers con sync.Pool
var bufPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

func process() {
    buf := bufPool.Get().(*bytes.Buffer)
    defer func() {
        buf.Reset()
        bufPool.Put(buf)
    }()
    // usar buf...
}

// 3. Evitar closures que capturan variables grandes
// 4. Usar arrays en vez de slices para tamaños fijos
// 5. Strings son inmutables: usar strings.Builder
var sb strings.Builder
for i := 0; i < 1000; i++ {
    sb.WriteString("hello")
}
result := sb.String()
```

---

## Profiling Memoria

```bash
# Memory profile
go test -memprofile=mem.prof -bench=.
go tool pprof mem.prof

# En runtime
import _ "net/http/pprof"
go func() {
    http.ListenAndServe(":6060", nil)
}()
# Visitar: http://localhost:6060/debug/pprof/heap
```

---

## Conceptos Relacionados

- [[Go Profiling (pprof)]] - Profiling
- [[Go Fundamentals]] - Fundamentos
- [[Go vs Python Performance]] - Comparación
- [[Goroutines Deep Dive]] - Stack de goroutines

---

*"Understanding memory is understanding performance."*
