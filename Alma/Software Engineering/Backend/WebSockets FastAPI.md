# WebSockets FastAPI 🔌

> Comunicación bidireccional en tiempo real.

---

## Básico

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()


@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            data = await websocket.receive_text()
            await websocket.send_text(f"Echo: {data}")
    except WebSocketDisconnect:
        print("Client disconnected")
```

---

## Connection Manager

```python
from typing import List


class ConnectionManager:
    def __init__(self):
        self.active: List[WebSocket] = []
    
    async def connect(self, websocket: WebSocket):
        await websocket.accept()
        self.active.append(websocket)
    
    def disconnect(self, websocket: WebSocket):
        self.active.remove(websocket)
    
    async def broadcast(self, message: str):
        for conn in self.active:
            await conn.send_text(message)


manager = ConnectionManager()


@app.websocket("/ws/{room}")
async def chat(websocket: WebSocket, room: str):
    await manager.connect(websocket)
    try:
        while True:
            data = await websocket.receive_text()
            await manager.broadcast(f"[{room}] {data}")
    except WebSocketDisconnect:
        manager.disconnect(websocket)
```

---

## JSON Messages

```python
from pydantic import BaseModel


class Message(BaseModel):
    type: str
    content: str


@app.websocket("/ws/json")
async def json_ws(websocket: WebSocket):
    await websocket.accept()
    while True:
        data = await websocket.receive_json()
        msg = Message(**data)
        await websocket.send_json({"received": msg.content})
```

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - Fundamentos
- [[SSE Server-Sent Events]] - Alternativa unidireccional
- [[Real-time Processing]] - Tiempo real
- [[Software Engineering]] - Índice

---

*"Real-time communication with WebSockets."*
