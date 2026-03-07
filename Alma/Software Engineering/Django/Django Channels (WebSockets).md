# Django Channels (WebSockets) 🔌

> WebSockets y comunicación real-time con Django Channels.

---

## Setup

```bash
pip install channels channels-redis
```

```python
# settings.py
INSTALLED_APPS = ['channels', ...]
ASGI_APPLICATION = 'myproject.asgi.application'
CHANNEL_LAYERS = {
    'default': {
        'BACKEND': 'channels_redis.core.RedisChannelLayer',
        'CONFIG': {"hosts": [("127.0.0.1", 6379)]},
    },
}
```

---

## Consumer

```python
from channels.generic.websocket import AsyncJsonWebsocketConsumer

class ChatConsumer(AsyncJsonWebsocketConsumer):
    async def connect(self):
        self.room_name = self.scope['url_route']['kwargs']['room']
        self.room_group = f'chat_{self.room_name}'
        
        await self.channel_layer.group_add(self.room_group, self.channel_name)
        await self.accept()
    
    async def disconnect(self, close_code):
        await self.channel_layer.group_discard(self.room_group, self.channel_name)
    
    async def receive_json(self, content):
        await self.channel_layer.group_send(self.room_group, {
            'type': 'chat.message',
            'message': content['message'],
            'username': self.scope['user'].username,
        })
    
    async def chat_message(self, event):
        await self.send_json({
            'message': event['message'],
            'username': event['username'],
        })
```

---

## Routing

```python
# routing.py
from django.urls import re_path
from . import consumers

websocket_urlpatterns = [
    re_path(r'ws/chat/(?P<room>\w+)/$', consumers.ChatConsumer.as_asgi()),
]

# asgi.py
from channels.routing import ProtocolTypeRouter, URLRouter
from channels.auth import AuthMiddlewareStack

application = ProtocolTypeRouter({
    "http": get_asgi_application(),
    "websocket": AuthMiddlewareStack(URLRouter(websocket_urlpatterns)),
})
```

---

## Conceptos Relacionados

- [[WebSockets FastAPI]] - WebSockets en FastAPI
- [[Django Middleware]] - Middleware
- [[Django Security]] - Auth en WebSockets

---

*"Real-time Django, no Node.js required."*
