# Go Profiling (pprof) 📊

> Herramientas de profiling integradas en Go para CPU, memoria y goroutines.

---

## CPU Profile

```go
import "runtime/pprof"

func main() {
    f, _ := os.Create("cpu.prof")
    pprof.StartCPUProfile(f)
    defer pprof.StopCPUProfile()

    // Tu código aquí
    heavyComputation()
}
```

```bash
go tool pprof cpu.prof
# (pprof) top10
# (pprof) web          # Abre gráfico
# (pprof) list main    # Código anotado
```

---

## HTTP pprof (Runtime)

```go
import _ "net/http/pprof"

func main() {
    go func() {
        log.Println(http.ListenAndServe(":6060", nil))
    }()
    // Tu app aquí
}
```

```bash
# CPU (30 segundos)
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30

# Heap
go tool pprof http://localhost:6060/debug/pprof/heap

# Goroutines
go tool pprof http://localhost:6060/debug/pprof/goroutine

# Web UI
go tool pprof -http=:8081 http://localhost:6060/debug/pprof/heap
```

---

## Benchmark Profiling

```bash
# CPU
go test -bench=BenchmarkProcess -cpuprofile=cpu.prof
go tool pprof cpu.prof

# Memory
go test -bench=BenchmarkProcess -memprofile=mem.prof
go tool pprof mem.prof

# Ambos
go test -bench=. -cpuprofile=cpu.prof -memprofile=mem.prof
```

---

## Trace

```go
import "runtime/trace"

func main() {
    f, _ := os.Create("trace.out")
    trace.Start(f)
    defer trace.Stop()
    // código...
}
```

```bash
go tool trace trace.out
# Abre browser con timeline visual
```

---

## Comandos Útiles pprof

| Comando | Uso |
|---------|-----|
| `top` | Top funciones por CPU/memoria |
| `list funcName` | Código fuente anotado |
| `web` | Grafo de llamadas (SVG) |
| `svg` | Exportar grafo |
| `peek funcName` | Callers/callees |
| `cum` | Ordenar por acumulado |

---

## Conceptos Relacionados

- [[Go Memory Model]] - Memoria
- [[Go Testing]] - Benchmarks
- [[Go vs Python Performance]] - Comparación

---

*"Profile first, optimize second."*
