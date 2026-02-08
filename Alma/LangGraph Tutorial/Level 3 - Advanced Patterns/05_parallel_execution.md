# 05 - Parallel Execution

## Ejecutar Nodos en Paralelo

Cuando nodos son independientes, pueden ejecutarse simultáneamente.

## Código Completo y Ejecutable

```python
"""
Ejecución Paralela en LangGraph
===============================
Múltiples nodos ejecutándose concurrentemente.
"""

from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, START, END
import operator
import time
import asyncio


class ParallelState(TypedDict):
    """Estado para ejecución paralela."""
    query: str
    web_result: str
    db_result: str
    cache_result: str
    combined_result: str
    timings: Annotated[list[str], operator.add]


# === NODOS INDEPENDIENTES (Pueden correr en paralelo) ===

def search_web(state: ParallelState) -> dict:
    """Busca en la web (simulado)."""
    start = time.time()
    time.sleep(0.5)  # Simular latencia de red
    elapsed = time.time() - start
    
    return {
        "web_result": f"🌐 Web: Resultado de búsqueda para '{state['query']}'",
        "timings": [f"Web: {elapsed:.2f}s"]
    }


def search_database(state: ParallelState) -> dict:
    """Busca en la base de datos (simulado)."""
    start = time.time()
    time.sleep(0.3)  # Simular consulta DB
    elapsed = time.time() - start
    
    return {
        "db_result": f"🗄️ DB: 42 registros encontrados",
        "timings": [f"DB: {elapsed:.2f}s"]
    }


def search_cache(state: ParallelState) -> dict:
    """Busca en caché (simulado)."""
    start = time.time()
    time.sleep(0.1)  # Caché es rápido
    elapsed = time.time() - start
    
    return {
        "cache_result": f"⚡ Cache: Hit parcial disponible",
        "timings": [f"Cache: {elapsed:.2f}s"]
    }


# === NODO AGREGADOR ===

def combine_results(state: ParallelState) -> dict:
    """Combina resultados de todas las fuentes."""
    combined = f"""
📋 Resultados Combinados:
{state.get('cache_result', 'N/A')}
{state.get('db_result', 'N/A')}
{state.get('web_result', 'N/A')}
    """.strip()
    
    return {
        "combined_result": combined,
        "timings": ["✅ Combinación completada"]
    }


# === VERSIÓN SECUENCIAL (Para comparar) ===

def build_sequential_graph():
    """Grafo secuencial (no paralelo)."""
    graph = StateGraph(ParallelState)
    
    graph.add_node("web", search_web)
    graph.add_node("db", search_database)
    graph.add_node("cache", search_cache)
    graph.add_node("combine", combine_results)
    
    # Secuencial: uno después del otro
    graph.add_edge(START, "cache")
    graph.add_edge("cache", "db")
    graph.add_edge("db", "web")
    graph.add_edge("web", "combine")
    graph.add_edge("combine", END)
    
    return graph.compile()


# === VERSIÓN PARALELA ===

def build_parallel_graph():
    """Grafo con ejecución paralela."""
    graph = StateGraph(ParallelState)
    
    graph.add_node("web", search_web)
    graph.add_node("db", search_database)
    graph.add_node("cache", search_cache)
    graph.add_node("combine", combine_results)
    
    # ⭐ PARALELO: Múltiples edges desde START
    graph.add_edge(START, "web")
    graph.add_edge(START, "db")
    graph.add_edge(START, "cache")
    
    # Todos convergen en combine
    graph.add_edge("web", "combine")
    graph.add_edge("db", "combine")
    graph.add_edge("cache", "combine")
    
    graph.add_edge("combine", END)
    
    return graph.compile()


# === EJECUTAR ===

if __name__ == "__main__":
    initial_state = {
        "query": "LangGraph parallel",
        "web_result": "",
        "db_result": "",
        "cache_result": "",
        "combined_result": "",
        "timings": []
    }
    
    print("=== Comparación Secuencial vs Paralelo ===\n")
    
    # Secuencial
    print("--- Ejecución Secuencial ---")
    seq_app = build_sequential_graph()
    start = time.time()
    seq_result = seq_app.invoke(initial_state.copy())
    seq_total = time.time() - start
    
    print(f"Tiempos: {', '.join(seq_result['timings'])}")
    print(f"⏱️ Total: {seq_total:.2f}s")
    
    # Paralelo
    print("\n--- Ejecución Paralela ---")
    par_app = build_parallel_graph()
    start = time.time()
    par_result = par_app.invoke(initial_state.copy())
    par_total = time.time() - start
    
    print(f"Tiempos: {', '.join(par_result['timings'])}")
    print(f"⏱️ Total: {par_total:.2f}s")
    
    # Comparación
    speedup = seq_total / par_total if par_total > 0 else 0
    print(f"\n🚀 Speedup: {speedup:.1f}x más rápido")
    
    print("\n--- Resultado Final ---")
    print(par_result["combined_result"])
```

## Salida Esperada

```
=== Comparación Secuencial vs Paralelo ===

--- Ejecución Secuencial ---
Tiempos: Cache: 0.10s, DB: 0.30s, Web: 0.50s, ✅ Combinación completada
⏱️ Total: 0.92s

--- Ejecución Paralela ---
Tiempos: Cache: 0.10s, DB: 0.30s, Web: 0.50s, ✅ Combinación completada
⏱️ Total: 0.55s

🚀 Speedup: 1.7x más rápido

--- Resultado Final ---
📋 Resultados Combinados:
⚡ Cache: Hit parcial disponible
🗄️ DB: 42 registros encontrados
🌐 Web: Resultado de búsqueda para 'LangGraph parallel'
```

## Cómo Funciona el Paralelismo

```
                    Secuencial                     Paralelo
                    
     START             ▼                 START ──┬──────┬──────┐
       │                                         ▼      ▼      ▼
       ▼                                      [cache] [db]  [web]
    [cache]                                      │      │      │
       │                                         └──────┼──────┘
       ▼                                                ▼
     [db]                                          [combine]
       │                                                │
       ▼                                               ▼
     [web]                                            END
       │               
       ▼               
   [combine]           
       │               
       ▼               
      END              
```

---

**🎉 ¡Nivel 3 Completado!**

Has dominado los patrones avanzados. En el Nivel 4, aprenderás deployment y mejores prácticas de producción.

[← Anterior](04_manejo_errores.md) | [Siguiente Nivel: Level 4 →](../Level%204%20-%20Production/README.md)
