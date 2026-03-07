# Go JSON and Serialization 📋

> Serialización JSON eficiente en Go.

---

## Encoding/Decoding Básico

```go
import "encoding/json"

type User struct {
    ID    int    `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email,omitempty"`
    Age   int    `json:"age,omitempty"`
}

// Struct → JSON
func toJSON(user User) ([]byte, error) {
    return json.Marshal(user)
}

// JSON → Struct
func fromJSON(data []byte) (*User, error) {
    var user User
    err := json.Unmarshal(data, &user)
    return &user, err
}

// Pretty print
func toPrettyJSON(user User) ([]byte, error) {
    return json.MarshalIndent(user, "", "  ")
}
```

---

## Tags Comunes

| Tag | Efecto |
|-----|--------|
| `json:"name"` | Renombrar campo |
| `json:"name,omitempty"` | Omitir si vacío |
| `json:"-"` | Excluir siempre |
| `json:",string"` | Número como string |

---

## Streaming con Encoder/Decoder

```go
// Más eficiente para HTTP que Marshal/Unmarshal
func handleCreateUser(w http.ResponseWriter, r *http.Request) {
    var user User
    if err := json.NewDecoder(r.Body).Decode(&user); err != nil {
        http.Error(w, err.Error(), 400)
        return
    }
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(user)
}
```

---

## Custom Marshaler

```go
type Money struct {
    Amount   int64
    Currency string
}

func (m Money) MarshalJSON() ([]byte, error) {
    return json.Marshal(struct {
        Amount   string `json:"amount"`
        Currency string `json:"currency"`
    }{
        Amount:   fmt.Sprintf("%.2f", float64(m.Amount)/100),
        Currency: m.Currency,
    })
}
```

---

## JSON Dinámico

```go
// Cuando no conoces la estructura
var data map[string]interface{}
json.Unmarshal([]byte(raw), &data)

// json.RawMessage para defer parsing
type Envelope struct {
    Type    string          `json:"type"`
    Payload json.RawMessage `json:"payload"`
}
```

---

## Conceptos Relacionados

- [[Go Structs and Methods]] - Structs y tags
- [[Go HTTP Server]] - HTTP con JSON
- [[Go Fundamentals]] - Fundamentos

---

*"JSON is Go's lingua franca for APIs."*
