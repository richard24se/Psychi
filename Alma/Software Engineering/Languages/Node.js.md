# Node.js 🟢

> JavaScript runtime para backend.

---

## HTTP Server

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ message: 'Hello Node.js' }));
});

server.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

---

## Express

```javascript
const express = require('express');
const app = express();

app.use(express.json());

app.get('/api/users', async (req, res) => {
    const users = await db.getUsers();
    res.json(users);
});

app.post('/api/users', async (req, res) => {
    const user = await db.createUser(req.body);
    res.status(201).json(user);
});

app.listen(3000);
```

---

## Async/Await

```javascript
async function fetchData() {
    try {
        const response = await fetch('https://api.example.com/data');
        const data = await response.json();
        return data;
    } catch (error) {
        console.error('Fetch error:', error);
        throw error;
    }
}

// Parallel
const [users, posts] = await Promise.all([
    fetchUsers(),
    fetchPosts()
]);
```

---

## Modules (ESM)

```javascript
// math.js
export const add = (a, b) => a + b;
export default class Calculator { }

// main.js
import Calculator, { add } from './math.js';
```

---

## Conceptos Relacionados

- [[TypeScript Basics]] - TypeScript
- [[Express]] - Framework web
- [[FastAPI Zero to Hero]] - Python alternativa
- [[Software Engineering]] - Índice

---

*"JavaScript everywhere."*
