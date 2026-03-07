# WebAssembly Basics 🕸️

> WebAssembly (WASM): código nativo en el browser.

---

## ¿Qué es?

```
Source Code (Rust/C/Go) → WASM binary → Browser/Runtime
```

---

## Rust → WASM

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn fibonacci(n: u32) -> u32 {
    match n {
        0 => 0,
        1 => 1,
        _ => fibonacci(n - 1) + fibonacci(n - 2),
    }
}
```

```bash
wasm-pack build --target web
```

---

## JavaScript Integration

```javascript
import init, { fibonacci } from './pkg/my_wasm.js';

async function run() {
    await init();
    console.log(fibonacci(40));  // Much faster than JS
}
run();
```

---

## Use Cases

| Caso | Ejemplo |
|------|---------|
| Performance-critical | Video editing, gaming |
| Existing code | Port C++ library to web |
| Computation | Scientific computing |
| Portability | Run anywhere (WASI) |

---

## Conceptos Relacionados

- [[Rust for Python Developers]] - Rust
- [[Web Vitals and Performance]] - Performance
- [[Progressive Web Apps]] - PWA

---

*"WebAssembly: near-native speed in the browser."*
