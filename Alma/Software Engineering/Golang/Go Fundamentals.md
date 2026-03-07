# Go Fundamentals 🐹

> Los fundamentos del lenguaje Go (Golang) creado por Google.

---

## ¿Por Qué Go?

| Característica | Detalle |
|----------------|---------|
| **Compilado** | Binarios nativos, sin runtime pesado |
| **Concurrente** | Goroutines y channels built-in |
| **Simple** | 25 keywords, curva de aprendizaje baja |
| **Rápido** | Comparable a C/C++ en rendimiento |
| **Tipado estático** | Seguridad en compilación |

---

## Tipos Básicos

```go
package main

import "fmt"

func main() {
    // Tipos primitivos
    var nombre string = "Richard"
    var edad int = 30
    var salario float64 = 5000.50
    var activo bool = true

    // Declaración corta
    ciudad := "Lima"
    pi := 3.14159

    // Constantes
    const MaxRetries = 3
    const AppName = "Fausto"

    fmt.Printf("Nombre: %s, Ciudad: %s\n", nombre, ciudad)
    fmt.Printf("Edad: %d, Activo: %t\n", edad, activo)
    fmt.Printf("Salario: %.2f, Pi: %.5f\n", salario, pi)
}
```

---

## Arrays y Slices

```go
// Arrays (tamaño fijo)
var numeros [5]int = [5]int{1, 2, 3, 4, 5}

// Slices (tamaño dinámico) - MÁS USADO
frutas := []string{"manzana", "pera", "uva"}
frutas = append(frutas, "mango")

// Slice de un array
sub := numeros[1:3] // [2, 3]

// Make para slices con capacidad
datos := make([]int, 0, 100) // len=0, cap=100
```

---

## Maps

```go
// Crear map
edades := map[string]int{
    "Richard": 30,
    "Ana":     25,
    "Carlos":  35,
}

// Acceder
edad, existe := edades["Richard"]
if existe {
    fmt.Println("Edad:", edad)
}

// Iterar
for nombre, edad := range edades {
    fmt.Printf("%s tiene %d años\n", nombre, edad)
}

// Eliminar
delete(edades, "Carlos")
```

---

## Control de Flujo

```go
// If-else
if edad >= 18 {
    fmt.Println("Mayor de edad")
} else if edad >= 13 {
    fmt.Println("Adolescente")
} else {
    fmt.Println("Niño")
}

// Switch
switch dia := "lunes"; dia {
case "lunes", "martes", "miércoles":
    fmt.Println("Inicio de semana")
case "jueves", "viernes":
    fmt.Println("Fin de semana laboral")
default:
    fmt.Println("Fin de semana")
}

// For (único loop en Go)
for i := 0; i < 10; i++ {
    fmt.Println(i)
}

// For como while
count := 0
for count < 5 {
    count++
}

// For infinito
for {
    // break cuando sea necesario
    break
}

// Range
for index, valor := range frutas {
    fmt.Printf("%d: %s\n", index, valor)
}
```

---

## Funciones

```go
// Función básica
func sumar(a, b int) int {
    return a + b
}

// Múltiples retornos
func dividir(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("división por cero")
    }
    return a / b, nil
}

// Named returns
func calcular(a, b int) (suma, resta int) {
    suma = a + b
    resta = a - b
    return // naked return
}

// Variadic
func sumarTodos(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

// Funciones como valores
multiplicar := func(a, b int) int {
    return a * b
}
```

---

## Punteros

```go
func main() {
    x := 42
    p := &x // puntero a x

    fmt.Println(*p) // 42 (dereferencia)
    *p = 100
    fmt.Println(x)  // 100

    // Nil pointer
    var ptr *int
    if ptr == nil {
        fmt.Println("Puntero nulo")
    }
}

// Paso por referencia
func duplicar(n *int) {
    *n *= 2
}
```

---

## Proyecto Mínimo

```
mi-proyecto/
├── go.mod          # Módulo (dependencias)
├── go.sum          # Checksums
├── main.go         # Entry point
├── internal/       # Código privado
│   └── handler/
└── pkg/            # Código público
    └── utils/
```

```bash
# Inicializar módulo
go mod init github.com/richard24se/mi-proyecto

# Ejecutar
go run main.go

# Compilar
go build -o app

# Tests
go test ./...

# Formatear
go fmt ./...
```

---

## Conceptos Relacionados

- [[Goroutines Deep Dive]] - Concurrencia
- [[Go Interfaces]] - Polimorfismo
- [[Go Error Handling]] - Manejo de errores
- [[Go vs Python Performance]] - Comparación
- [[Software Engineering]] - Índice

---

*"Go: Simple, fast, concurrent."*
