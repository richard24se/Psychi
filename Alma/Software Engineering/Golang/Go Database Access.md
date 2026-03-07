# Go Database Access 🗄️

> Acceso a bases de datos en Go con database/sql y GORM.

---

## database/sql (stdlib)

```go
import (
    "database/sql"
    _ "github.com/lib/pq"
)

func main() {
    db, err := sql.Open("postgres",
        "host=localhost port=5432 user=admin password=secret dbname=mydb sslmode=disable")
    if err != nil {
        log.Fatal(err)
    }
    defer db.Close()

    // Configurar pool
    db.SetMaxOpenConns(25)
    db.SetMaxIdleConns(5)
    db.SetConnMaxLifetime(5 * time.Minute)

    if err := db.Ping(); err != nil {
        log.Fatal(err)
    }
}
```

---

## Queries

```go
// Query una fila
func GetUser(db *sql.DB, id int) (*User, error) {
    var user User
    err := db.QueryRow(
        "SELECT id, name, email FROM users WHERE id = $1", id,
    ).Scan(&user.ID, &user.Name, &user.Email)
    if errors.Is(err, sql.ErrNoRows) {
        return nil, ErrNotFound
    }
    return &user, err
}

// Query múltiples filas
func ListUsers(db *sql.DB) ([]User, error) {
    rows, err := db.Query("SELECT id, name, email FROM users ORDER BY id")
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var users []User
    for rows.Next() {
        var u User
        if err := rows.Scan(&u.ID, &u.Name, &u.Email); err != nil {
            return nil, err
        }
        users = append(users, u)
    }
    return users, rows.Err()
}

// Insert
func CreateUser(db *sql.DB, u *User) error {
    return db.QueryRow(
        "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id",
        u.Name, u.Email,
    ).Scan(&u.ID)
}
```

---

## Transacciones

```go
func TransferMoney(db *sql.DB, from, to int, amount float64) error {
    tx, err := db.Begin()
    if err != nil {
        return err
    }
    defer tx.Rollback() // No-op si ya committed

    _, err = tx.Exec("UPDATE accounts SET balance = balance - $1 WHERE id = $2", amount, from)
    if err != nil {
        return err
    }

    _, err = tx.Exec("UPDATE accounts SET balance = balance + $1 WHERE id = $2", amount, to)
    if err != nil {
        return err
    }

    return tx.Commit()
}
```

---

## sqlx (Extensión)

```go
import "github.com/jmoiron/sqlx"

type User struct {
    ID    int    `db:"id"`
    Name  string `db:"name"`
    Email string `db:"email"`
}

// Get one
var user User
err := db.Get(&user, "SELECT * FROM users WHERE id=$1", 1)

// Select many
var users []User
err := db.Select(&users, "SELECT * FROM users")

// Named queries
_, err := db.NamedExec(
    "INSERT INTO users (name, email) VALUES (:name, :email)", user)
```

---

## Conceptos Relacionados

- [[Go Fundamentals]] - Fundamentos
- [[Go Error Handling]] - sql.ErrNoRows
- [[Go Testing]] - Tests con DB

---

*"database/sql is simple, powerful, and production-ready."*
