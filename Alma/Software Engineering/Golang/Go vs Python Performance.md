# Go vs Python Performance ⚡

> Comparación de rendimiento entre Go y Python para diferentes escenarios.

---

## Benchmark General

| Métrica | Python | Go | Diferencia |
|---------|--------|-----|-----------|
| **HTTP req/s** | ~5K (uvicorn) | ~50K+ | 10x |
| **Startup** | ~200ms | ~5ms | 40x |
| **Memory base** | ~30MB | ~5MB | 6x |
| **Concurrencia** | GIL limita | Goroutines nativas | ∞ |
| **Binary size** | Requiere runtime | ~10MB standalone | N/A |
| **Compilación** | Interpretado | ~2s compile | Más rápido en dev |

---

## CPU-Bound

```python
# Python - Fibonacci
# ~15 seconds para fib(40)
def fib(n):
    if n <= 1:
        return n
    return fib(n-1) + fib(n-2)

result = fib(40)
```

```go
// Go - Fibonacci
// ~0.5 seconds para fib(40)
func fib(n int) int {
    if n <= 1 {
        return n
    }
    return fib(n-1) + fib(n-2)
}
```

**Go gana 30x** en CPU-bound por compilación nativa.

---

## I/O-Bound (Async)

```python
# Python - AsyncIO
# Rendimiento similar a Go con asyncio
import asyncio
import aiohttp

async def fetch_all(urls):
    async with aiohttp.ClientSession() as session:
        tasks = [session.get(url) for url in urls]
        return await asyncio.gather(*tasks)
```

```go
// Go - Goroutines
func fetchAll(urls []string) []string {
    results := make([]string, len(urls))
    var wg sync.WaitGroup
    for i, url := range urls {
        wg.Add(1)
        go func(idx int, u string) {
            defer wg.Done()
            resp, _ := http.Get(u)
            body, _ := io.ReadAll(resp.Body)
            results[idx] = string(body)
        }(i, url)
    }
    wg.Wait()
    return results
}
```

**Similares** en I/O-bound, Python con asyncio se acerca.

---

## Cuándo Usar Cada Uno

| Escenario | Mejor | Por qué |
|-----------|-------|---------|
| **APIs de alto tráfico** | Go | Rendimiento nativo |
| **ML/Data Science** | Python | Ecosistema (numpy, pandas) |
| **CLI tools** | Go | Binary único, cross-compile |
| **Prototipos** | Python | Más rápido de escribir |
| **Microservicios** | Go | Bajo memory footprint |
| **Scripts/Automation** | Python | Más expresivo |
| **ETL pipelines** | Python | Airflow, pandas, polars |
| **System programming** | Go | Goroutines, performance |
| **AI/LLM agents** | Python | LangGraph, ADK, SDKs |
| **Load testing** | Go | Concurrencia masiva |

---

## Hybrid Approach (Lo Mejor de Ambos)

```
┌─────────────────────────────────────────┐
│  Arquitectura Híbrida Python + Go       │
├─────────────────────────────────────────┤
│                                         │
│  Python                    Go           │
│  ├── AI/ML agents          ├── API GW  │
│  ├── Data pipelines        ├── Workers │
│  ├── RAG system            ├── CLI     │
│  └── Orchestration         └── Sync    │
│                                         │
│  Comunicación: gRPC / Message Queue     │
└─────────────────────────────────────────┘
```

> [!TIP]
> El CV de Richard usa exactamente esta estrategia: Python para AI/backend, Go para herramientas de performance como Sthenos y Mercury.

---

## Optimización Python para Cerrar la Brecha

| Técnica Python | Mejora |
|----------------|--------|
| `uvloop` | 2-4x event loop |
| `asyncio` | Non-blocking I/O |
| `__slots__` | 40% menos memoria |
| Generators | Lazy processing |
| `multiprocessing` | Bypass GIL |
| Cython/PyPy | Near-C speed |

---

## Conceptos Relacionados

- [[Go Fundamentals]] - Fundamentos Go
- [[Go Memory Model]] - Memoria Go
- [[Go Profiling (pprof)]] - Profiling Go
- [[Python Profiling with cProfile]] - Profiling Python
- [[Non-Blocking IO Architecture]] - AsyncIO

---

*"Use Python for thinking, Go for doing."*
