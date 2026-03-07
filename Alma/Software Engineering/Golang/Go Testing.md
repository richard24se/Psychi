# Go Testing 🧪

> Testing built-in en Go: tests, benchmarks, y examples.

---

## Test Básico

```go
// math.go
package math

func Add(a, b int) int {
    return a + b
}

// math_test.go
package math

import "testing"

func TestAdd(t *testing.T) {
    result := Add(2, 3)
    if result != 5 {
        t.Errorf("Add(2, 3) = %d; want 5", result)
    }
}
```

```bash
go test ./...
go test -v ./...        # Verbose
go test -run TestAdd    # Solo un test
go test -count=1 ./...  # Sin cache
```

---

## Table-Driven Tests

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positivos", 2, 3, 5},
        {"negativos", -1, -2, -3},
        {"zero", 0, 0, 0},
        {"mixed", -1, 5, 4},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Add(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("Add(%d, %d) = %d; want %d",
                    tt.a, tt.b, result, tt.expected)
            }
        })
    }
}
```

---

## Testify (Assertions)

```go
import "github.com/stretchr/testify/assert"

func TestUser(t *testing.T) {
    user := NewUser("Richard", "richard@example.com")

    assert.Equal(t, "Richard", user.Name)
    assert.NotEmpty(t, user.Email)
    assert.True(t, user.Active)
    assert.NotNil(t, user)
}

func TestCreateUserError(t *testing.T) {
    _, err := NewUserValidated("", "invalid")
    assert.Error(t, err)
    assert.Contains(t, err.Error(), "name is required")
}
```

---

## Mocks con Interfaces

```go
// service.go
type UserRepository interface {
    FindByID(id int) (*User, error)
}

type UserService struct {
    repo UserRepository
}

func (s *UserService) GetUser(id int) (*User, error) {
    return s.repo.FindByID(id)
}

// service_test.go
type MockUserRepo struct {
    users map[int]*User
}

func (m *MockUserRepo) FindByID(id int) (*User, error) {
    user, ok := m.users[id]
    if !ok {
        return nil, ErrNotFound
    }
    return user, nil
}

func TestGetUser(t *testing.T) {
    mock := &MockUserRepo{
        users: map[int]*User{
            1: {ID: 1, Name: "Richard"},
        },
    }
    service := &UserService{repo: mock}

    user, err := service.GetUser(1)
    assert.NoError(t, err)
    assert.Equal(t, "Richard", user.Name)

    _, err = service.GetUser(999)
    assert.ErrorIs(t, err, ErrNotFound)
}
```

---

## Benchmarks

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(100, 200)
    }
}

// go test -bench=. -benchmem
// BenchmarkAdd-8   1000000000   0.25 ns/op   0 B/op   0 allocs/op
```

---

## Test Helpers

```go
func setupTestDB(t *testing.T) *sql.DB {
    t.Helper()
    db, err := sql.Open("sqlite3", ":memory:")
    if err != nil {
        t.Fatal(err)
    }
    t.Cleanup(func() {
        db.Close()
    })
    return db
}
```

---

## Coverage

```bash
go test -cover ./...
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out  # Abrir en browser
```

---

## Conceptos Relacionados

- [[Go Fundamentals]] - Fundamentos
- [[Go Interfaces]] - Mocks con interfaces
- [[Go HTTP Server]] - Testing HTTP
- [[Go Error Handling]] - Testing errores

---

*"Write tests. Not too many. Mostly integration."*
