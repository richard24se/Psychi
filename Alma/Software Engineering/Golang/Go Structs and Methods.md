# Go Structs and Methods 🏗️

> Tipos compuestos y métodos en Go.

---

## Definición

```go
type User struct {
    ID        int
    Name      string
    Email     string
    Active    bool
    CreatedAt time.Time
}

// Inicialización
user := User{
    ID:     1,
    Name:   "Richard",
    Email:  "richard@example.com",
    Active: true,
}

// Acceso
fmt.Println(user.Name)
```

---

## Métodos

```go
// Value receiver (no modifica el struct)
func (u User) FullName() string {
    return u.Name
}

// Pointer receiver (puede modificar el struct)
func (u *User) Deactivate() {
    u.Active = false
}

func (u *User) UpdateEmail(email string) {
    u.Email = email
}
```

> [!TIP]
> Usar pointer receiver cuando: el método modifica el struct, el struct es grande, o por consistencia.

---

## Embedding (Composición)

```go
type Address struct {
    Street string
    City   string
    State  string
}

type Employee struct {
    User    // Embedded (promoted fields)
    Address // Embedded
    Role    string
    Salary  float64
}

func main() {
    emp := Employee{
        User:    User{ID: 1, Name: "Richard"},
        Address: Address{City: "Lima"},
        Role:    "Engineer",
    }
    // Campos promovidos
    fmt.Println(emp.Name)  // User.Name
    fmt.Println(emp.City)  // Address.City
}
```

---

## Constructor Pattern

```go
func NewUser(name, email string) *User {
    return &User{
        ID:        generateID(),
        Name:      name,
        Email:     email,
        Active:    true,
        CreatedAt: time.Now(),
    }
}

// Con validación
func NewUserValidated(name, email string) (*User, error) {
    if name == "" {
        return nil, errors.New("name is required")
    }
    if !isValidEmail(email) {
        return nil, errors.New("invalid email")
    }
    return NewUser(name, email), nil
}
```

---

## Tags

```go
type APIResponse struct {
    ID        int       `json:"id"`
    Name      string    `json:"name"`
    Email     string    `json:"email,omitempty"`
    Password  string    `json:"-"` // Excluir de JSON
    CreatedAt time.Time `json:"created_at" db:"created_at"`
}
```

---

## Conceptos Relacionados

- [[Go Interfaces]] - Interfaces
- [[Go Fundamentals]] - Fundamentos
- [[Go JSON and Serialization]] - JSON
- [[Go Database Access]] - DB

---

*"Composition over inheritance."*
