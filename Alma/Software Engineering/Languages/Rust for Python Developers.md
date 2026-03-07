# Rust for Python Developers 🦀

> Rust fundamentals desde la perspectiva de un Python developer.

---

## Ownership

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;  // s1 is MOVED, can't use s1 anymore
    
    // Borrowing
    let s3 = String::from("world");
    let len = calculate_length(&s3);  // Borrow, s3 still valid
    
    // Mutable borrow
    let mut s4 = String::from("hello");
    change(&mut s4);
}

fn calculate_length(s: &String) -> usize {
    s.len()
}

fn change(s: &mut String) {
    s.push_str(", world");
}
```

---

## Python vs Rust

| Python | Rust |
|--------|------|
| `list[int]` | `Vec<i32>` |
| `dict[str, int]` | `HashMap<String, i32>` |
| `Optional[int]` | `Option<i32>` |
| `try/except` | `Result<T, E>` |
| GC | Ownership system |
| Dynamic typing | Static typing |
| Slow (interpreted) | Fast (compiled) |

---

## Error Handling

```rust
fn read_file(path: &str) -> Result<String, std::io::Error> {
    let content = std::fs::read_to_string(path)?;
    Ok(content)
}
```

---

## Conceptos Relacionados

- [[Go Fundamentals]] - Go
- [[Python Performance]] - Python speed
- [[WebAssembly Basics]] - Rust → WASM

---

*"Rust: performance and safety guaranteed."*
