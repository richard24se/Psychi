# Benchmarking with pytest-benchmark 🏎️

> Benchmarking reproducible y estadísticamente válido con pytest-benchmark.

---

## Instalación

```bash
pip install pytest-benchmark
```

---

## Benchmark Básico

```python
# test_performance.py

def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

def fibonacci_iterative(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a

def test_fib_recursive(benchmark):
    result = benchmark(fibonacci, 20)
    assert result == 6765

def test_fib_iterative(benchmark):
    result = benchmark(fibonacci_iterative, 20)
    assert result == 6765
```

```bash
pytest test_performance.py --benchmark-only
```

---

## Opciones de Benchmark

```python
def test_complex_operation(benchmark):
    # Con setup (no se incluye en el timing)
    data = list(range(10000))
    
    benchmark.pedantic(
        sorted,
        args=(data,),
        iterations=100,
        rounds=10,
        warmup_rounds=5,
    )
```

---

## Comparar Implementaciones

```python
import json
import orjson
import msgpack

TEST_DATA = {"users": [{"id": i, "name": f"User {i}"} for i in range(100)]}

def test_json_serialize(benchmark):
    benchmark(json.dumps, TEST_DATA)

def test_orjson_serialize(benchmark):
    benchmark(orjson.dumps, TEST_DATA)

def test_msgpack_serialize(benchmark):
    benchmark(msgpack.packb, TEST_DATA)
```

```bash
# Comparar con historial
pytest --benchmark-compare
pytest --benchmark-autosave
```

---

## Output Ejemplo

```
Name                    Min        Max      Mean     Rounds
--------------------------------------------------------------
test_orjson_serialize   2.1μs     5.3μs    2.8μs    10000
test_json_serialize     15.2μs    22.1μs   17.5μs   10000
test_msgpack_serialize  8.3μs     12.1μs   9.7μs    10000
```

---

## CLI Útiles

```bash
# Solo benchmarks
pytest --benchmark-only

# Guardar resultado
pytest --benchmark-save=baseline

# Comparar con baseline
pytest --benchmark-compare=baseline

# Formato tabla
pytest --benchmark-columns=min,max,mean,stddev

# Histogram
pytest --benchmark-histogram
```

---

## Conceptos Relacionados

- [[Python Profiling with cProfile]] - CPU profiling
- [[Memory Profiling with Memray]] - Memory profiling
- [[Go vs Python Performance]] - Comparación

---

*"If you can't measure it, you can't improve it."*
