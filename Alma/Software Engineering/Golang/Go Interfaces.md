# Go Interfaces 🔌

> Polimorfismo implícito en Go: si camina como pato y hace quack como pato...

---

## Definición

```go
type Shape interface {
    Area() float64
    Perimeter() float64
}
```

En Go, no hay `implements`. Un tipo satisface una interface automáticamente si implementa todos sus métodos.

---

## Implementación Implícita

```go
type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.Width + r.Height)
}

type Circle struct {
    Radius float64
}

func (c Circle) Area() float64 {
    return math.Pi * c.Radius * c.Radius
}

func (c Circle) Perimeter() float64 {
    return 2 * math.Pi * c.Radius
}

// Ambos satisfacen Shape sin declararlo explícitamente
func PrintShapeInfo(s Shape) {
    fmt.Printf("Area: %.2f, Perimeter: %.2f\n", s.Area(), s.Perimeter())
}
```

---

## Interface Vacía

```go
// interface{} o any (Go 1.18+) acepta cualquier tipo
func PrintAnything(v any) {
    fmt.Printf("Type: %T, Value: %v\n", v, v)
}

// Type assertion
func Process(v any) {
    if str, ok := v.(string); ok {
        fmt.Println("Es string:", str)
    }
}

// Type switch
func Describe(v any) string {
    switch val := v.(type) {
    case int:
        return fmt.Sprintf("Entero: %d", val)
    case string:
        return fmt.Sprintf("String: %s", val)
    case []int:
        return fmt.Sprintf("Slice de %d elementos", len(val))
    default:
        return "Tipo desconocido"
    }
}
```

---

## Interfaces Comunes de la stdlib

| Interface | Métodos | Uso |
|-----------|---------|-----|
| `io.Reader` | `Read(p []byte) (n int, err error)` | Lectura de datos |
| `io.Writer` | `Write(p []byte) (n int, err error)` | Escritura de datos |
| `fmt.Stringer` | `String() string` | Representación de texto |
| `error` | `Error() string` | Manejo de errores |
| `sort.Interface` | `Len, Less, Swap` | Ordenamiento |

---

## Composición de Interfaces

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}

type ReadWriter interface {
    Reader
    Writer
}

// Uso
func CopyData(rw ReadWriter) error {
    buf := make([]byte, 1024)
    n, err := rw.Read(buf)
    if err != nil {
        return err
    }
    _, err = rw.Write(buf[:n])
    return err
}
```

---

## Patrón Repository

```go
type UserRepository interface {
    FindByID(id int) (*User, error)
    FindAll() ([]User, error)
    Create(user *User) error
    Update(user *User) error
    Delete(id int) error
}

// Implementación PostgreSQL
type PostgresUserRepo struct {
    db *sql.DB
}

func (r *PostgresUserRepo) FindByID(id int) (*User, error) {
    // SQL query...
}

// Implementación in-memory para tests
type InMemoryUserRepo struct {
    users map[int]*User
}

func (r *InMemoryUserRepo) FindByID(id int) (*User, error) {
    user, ok := r.users[id]
    if !ok {
        return nil, ErrNotFound
    }
    return user, nil
}
```

---

## Best Practices

| Práctica | Descripción |
|----------|-------------|
| Interfaces pequeñas | 1-3 métodos es ideal |
| Definir donde se usa | No donde se implementa |
| Aceptar interfaces, retornar structs | Flexibilidad |
| No crear interfaces prematuramente | Solo cuando hay 2+ implementaciones |

---

## Conceptos Relacionados

- [[Go Structs and Methods]] - Structs
- [[Go Error Handling]] - Error interface
- [[Go Testing]] - Mocks con interfaces
- [[Go Fundamentals]] - Fundamentos

---

*"The bigger the interface, the weaker the abstraction."*
