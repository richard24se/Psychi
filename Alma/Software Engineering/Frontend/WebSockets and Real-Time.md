# WebSockets and Real-Time 🔌

> Comunicación bidireccional en tiempo real.

---

## WebSocket Client

```typescript
class WebSocketClient {
  private ws: WebSocket | null = null;
  private reconnectAttempts = 0;

  connect(url: string) {
    this.ws = new WebSocket(url);
    this.ws.onopen = () => { this.reconnectAttempts = 0; };
    this.ws.onmessage = (event) => { this.handleMessage(JSON.parse(event.data)); };
    this.ws.onclose = () => { this.reconnect(url); };
  }

  send(type: string, data: any) {
    this.ws?.send(JSON.stringify({ type, data }));
  }

  private reconnect(url: string) {
    const delay = Math.min(1000 * 2 ** this.reconnectAttempts, 30000);
    setTimeout(() => { this.reconnectAttempts++; this.connect(url); }, delay);
  }
}
```

---

## Socket.IO

```typescript
import { io } from 'socket.io-client';

const socket = io('ws://localhost:3000', { auth: { token: 'jwt-token' } });

socket.on('connect', () => console.log('Connected'));
socket.on('notification', (data) => showNotification(data));
socket.emit('join_room', { room: 'chat-123' });
socket.emit('message', { text: 'Hello!', room: 'chat-123' });
```

---

## SSE (Server-Sent Events)

```typescript
const source = new EventSource('/api/stream');
source.onmessage = (event) => { updateUI(JSON.parse(event.data)); };
source.onerror = () => { source.close(); };
```

---

## Conceptos Relacionados

- [[Django Channels (WebSockets)]] - Django WS
- [[React Hooks Deep Dive]] - React hooks
- [[Event-Driven Architecture]] - Events

---

*"Real-time: because polling is so 2010."*
