# Go Modules and Packages 📦

> Sistema de módulos y gestión de dependencias en Go.

---

## Módulos

```bash
# Crear módulo
go mod init github.com/richard24se/myapp

# Agregar dependencia
go get github.com/gin-gonic/gin@latest

# Limpiar dependencias no usadas
go mod tidy

# Vendor (copiar deps localmente)
go mod vendor
```

---

## Estructura de Paquetes

```
myapp/
├── go.mod
├── go.sum
├── main.go
├── cmd/                  # Entry points
│   ├── api/
│   │   └── main.go
│   └── worker/
│       └── main.go
├── internal/             # Código privado (no importable)
│   ├── handler/
│   │   └── user.go
│   ├── service/
│   │   └── user.go
│   └── repository/
│       └── user.go
├── pkg/                  # Código público (importable)
│   └── utils/
│       └── strings.go
└── config/
    └── config.go
```

---

## Importar y Exportar

```go
// pkg/utils/strings.go
package utils

// Capitalizada = Exportada (pública)
func ToUpperFirst(s string) string {
    if len(s) == 0 {
        return s
    }
    return strings.ToUpper(s[:1]) + s[1:]
}

// minúscula = privada al paquete
func validate(s string) bool {
    return len(s) > 0
}
```

```go
// main.go
package main

import (
    "fmt"
    "github.com/richard24se/myapp/pkg/utils"
)

func main() {
    result := utils.ToUpperFirst("hello")
    fmt.Println(result) // "Hello"
}
```

---

## Internal Package

```go
// internal/service/user.go
// Solo importable por código dentro de myapp/
package service

type UserService struct {
    repo repository.UserRepository
}
```

---

## Init Function

```go
package config

import "os"

var DatabaseURL string

func init() {
    // Se ejecuta automáticamente al importar el paquete
    DatabaseURL = os.Getenv("DATABASE_URL")
    if DatabaseURL == "" {
        DatabaseURL = "postgres://localhost/mydb"
    }
}
```

---

## Conceptos Relacionados

- [[Go Fundamentals]] - Fundamentos
- [[Go Testing]] - Testing
- [[Go CLI Applications]] - CLI apps

---

*"A little copying is better than a little dependency."*
