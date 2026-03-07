# Go Starlark Scripting ⭐

> Starlark: lenguaje de scripting embeddable para Go (usado en Bazel, Sthenos).

---

## ¿Qué es Starlark?

Starlark es un dialecto de Python creado por Google, diseñado para ser:

| Característica | Descripción |
|----------------|-------------|
| **Determinístico** | Misma entrada = misma salida |
| **Hermético** | Sin I/O ni efectos secundarios |
| **Embeddable** | Se integra en apps Go/Java |
| **Familiar** | Sintaxis similar a Python |

---

## Integrar en Go

```go
import (
    "go.starlark.net/starlark"
    "go.starlark.net/starlarkstruct"
)

func main() {
    // Ejecutar script Starlark
    thread := &starlark.Thread{Name: "main"}
    
    globals, err := starlark.ExecFile(thread, "config.star", nil, nil)
    if err != nil {
        log.Fatal(err)
    }

    // Leer resultado
    result := globals["config"]
    fmt.Println(result)
}
```

---

## Script Starlark Ejemplo

```python
# config.star
# Configuración de load testing (como en Sthenos)

config = {
    "target": "https://api.example.com",
    "duration": "30s",
    "workers": 10,
    "scenarios": [
        {
            "name": "GET users",
            "method": "GET",
            "path": "/api/v1/users",
            "weight": 70,
        },
        {
            "name": "POST order",
            "method": "POST",
            "path": "/api/v1/orders",
            "body": {"item": "widget", "qty": 1},
            "weight": 30,
        },
    ],
}
```

---

## Exponer Funciones Go a Starlark

```go
// Registrar funciones custom
predeclared := starlark.StringDict{
    "http_get": starlark.NewBuiltin("http_get", httpGetFn),
    "sleep":    starlark.NewBuiltin("sleep", sleepFn),
}

func httpGetFn(thread *starlark.Thread, b *starlark.Builtin,
    args starlark.Tuple, kwargs []starlark.Tuple) (starlark.Value, error) {
    
    var url string
    if err := starlark.UnpackArgs(b.Name(), args, kwargs, "url", &url); err != nil {
        return nil, err
    }
    
    resp, err := http.Get(url)
    if err != nil {
        return starlark.None, err
    }
    defer resp.Body.Close()
    
    return starlark.MakeInt(resp.StatusCode), nil
}
```

---

## Caso de Uso: Load Testing (Sthenos)

```python
# scenario.star
def setup():
    return {
        "base_url": "https://api.example.com",
        "headers": {"Authorization": "Bearer " + env("API_TOKEN")},
    }

def scenario(ctx):
    # GET request
    resp = http_get(ctx.base_url + "/users")
    assert_status(resp, 200)
    
    # POST request
    resp = http_post(ctx.base_url + "/orders", json={"item": "widget"})
    assert_status(resp, 201)
    
    return {"success": True}
```

---

## Starlark vs Otras Opciones

| Feature | Starlark | Lua | JavaScript |
|---------|----------|-----|------------|
| Determinístico | ✅ | ❌ | ❌ |
| Sintaxis Python | ✅ | ❌ | ❌ |
| Sin I/O built-in | ✅ | ❌ | ❌ |
| Go integration | ✅ Nativo | Plugin | Plugin |
| Seguridad | ✅ Sandboxed | Parcial | Parcial |

---

## Conceptos Relacionados

- [[Go Fundamentals]] - Fundamentos Go
- [[Go Interfaces]] - Extensibilidad
- [[Go CLI Applications]] - Apps CLI

---

*"Starlark: Python-like scripting, Go-powered execution."*
