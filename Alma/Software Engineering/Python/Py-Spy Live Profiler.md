# Py-Spy Live Profiler 🔍

> Profiling en vivo de procesos Python sin instrumentación ni restart.

---

## Instalación

```bash
pip install py-spy
```

---

## Uso Principal

```bash
# Top (like htop para Python)
py-spy top --pid 12345

# Grabar flamegraph SVG
py-spy record -o profile.svg --pid 12345

# Grabar desde inicio
py-spy record -o profile.svg -- python mi_app.py

# Dump de stacks actual
py-spy dump --pid 12345
```

---

## Opciones Útiles

```bash
# Sampling rate (default 100Hz)
py-spy record --rate 200 -o profile.svg --pid 12345

# Incluir código nativo (C extensions)
py-spy record --native -o profile.svg --pid 12345

# Formato speedscope (interactivo en browser)
py-spy record -f speedscope -o profile.json -- python app.py

# Solo un thread
py-spy record --threads -o profile.svg --pid 12345

# Subprocesses
py-spy record --subprocesses -o profile.svg --pid 12345
```

---

## Caso de Uso: Debugging en Producción

```bash
# 1. Encontrar PID
ps aux | grep python

# 2. Ver qué está haciendo AHORA
py-spy dump --pid 12345

# 3. Grabar 30 segundos
py-spy record -d 30 -o prod_profile.svg --pid 12345

# 4. Abrir SVG en browser para analizar
```

> [!TIP]
> py-spy NO requiere reiniciar la app. Ideal para debugging en producción.

---

## py-spy vs cProfile vs memray

| Feature | py-spy | cProfile | memray |
|---------|--------|----------|--------|
| **Foco** | CPU (live) | CPU (total) | Memoria |
| **Requiere cambios** | ❌ | ✅ | ✅ |
| **Producción-safe** | ✅ | ❌ | ❌ |
| **Overhead** | ~1% | ~30% | ~20% |
| **Output** | Flamegraph | Stats | Flamegraph |

---

## Conceptos Relacionados

- [[Python Profiling with cProfile]] - cProfile
- [[Memory Profiling with Memray]] - Memray
- [[Non-Blocking IO Architecture]] - Async profiling

---

*"Attach to any running Python process. No restart needed."*
