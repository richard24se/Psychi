# Sistema de Atención al Cliente Inteligente 💬

> Chatbot multi-agente con escalamiento automático a humanos.

---

## Overview del Sistema

![[Customer Service System.canvas]]

**Context:** Customer Profile, Order History, Previous Tickets

---

## Paso 1: Estructura del Proyecto

```
customer_service/
├── __init__.py
├── agent.py              # Router principal
├── sub_agents/
│   ├── __init__.py
│   ├── faq_agent.py      # Preguntas frecuentes
│   ├── order_agent.py    # Estado de pedidos
│   ├── technical.py      # Soporte técnico
│   └── escalation.py     # Escalamiento
├── tools/
│   ├── __init__.py
│   ├── knowledge_base.py # Búsqueda en KB
│   ├── order_tools.py    # Consulta pedidos
│   └── ticket_tools.py   # Gestión tickets
├── models/
│   ├── __init__.py
│   └── schemas.py
└── tests/
    └── test_support.py
```

---

## Paso 2: Modelos de Datos

```python
# models/schemas.py
"""Modelos para customer service."""
from pydantic import BaseModel, Field
from typing import Literal, Optional
from datetime import datetime
from enum import Enum


class TicketPriority(str, Enum):
    """Prioridad del ticket."""
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    URGENT = "urgent"


class TicketCategory(str, Enum):
    """Categoría del ticket."""
    BILLING = "billing"
    ORDER = "order"
    TECHNICAL = "technical"
    ACCOUNT = "account"
    GENERAL = "general"


class CustomerContext(BaseModel):
    """Contexto del cliente."""
    customer_id: str
    name: str
    email: str
    tier: Literal["basic", "premium", "enterprise"]
    account_age_days: int
    open_tickets: int = 0
    total_orders: int = 0
    lifetime_value: float = 0.0


class Order(BaseModel):
    """Información de pedido."""
    order_id: str
    status: Literal["pending", "processing", "shipped", "delivered", "cancelled"]
    items: list[str]
    total: float
    created_at: datetime
    estimated_delivery: Optional[datetime] = None
    tracking_number: Optional[str] = None


class SupportTicket(BaseModel):
    """Ticket de soporte."""
    ticket_id: str
    customer_id: str
    category: TicketCategory
    priority: TicketPriority
    subject: str
    messages: list[dict]
    status: Literal["open", "pending", "resolved", "escalated"]
    assigned_to: Optional[str] = None
    created_at: datetime
    resolved_at: Optional[datetime] = None


class ChatResponse(BaseModel):
    """Respuesta del chatbot."""
    message: str
    category: TicketCategory
    confidence: float = Field(ge=0, le=1)
    escalated: bool = False
    ticket_id: Optional[str] = None
    suggested_actions: list[str] = []
```

---

## Paso 3: Tools de Consulta

```python
# tools/knowledge_base.py
"""Herramientas para búsqueda en knowledge base."""
from google.adk.tools import FunctionTool
import logging

logger = logging.getLogger(__name__)


async def search_faq(query: str, category: str = "general") -> list:
    """
    Busca en la base de conocimiento FAQ.
    
    Args:
        query: Pregunta del usuario.
        category: Categoría para filtrar.
    
    Returns:
        list: Artículos relevantes con respuestas.
    """
    logger.info(f"Buscando FAQ: {query} en {category}")
    
    # Simulación de KB (en producción: vector search)
    faq_db = {
        "billing": [
            {
                "question": "¿Cómo cambio mi método de pago?",
                "answer": "Ve a Configuración > Métodos de pago > Agregar o editar.",
                "relevance": 0.95
            },
            {
                "question": "¿Cuándo se cobra mi suscripción?",
                "answer": "Se cobra el mismo día de cada mes en que te suscribiste.",
                "relevance": 0.88
            }
        ],
        "order": [
            {
                "question": "¿Cómo rastreo mi pedido?",
                "answer": "En tu cuenta, ve a Mis Pedidos y haz clic en el número de tracking.",
                "relevance": 0.92
            },
            {
                "question": "¿Puedo cancelar mi pedido?",
                "answer": "Puedes cancelar dentro de las primeras 24 horas si no ha sido enviado.",
                "relevance": 0.90
            }
        ],
        "technical": [
            {
                "question": "¿Cómo reseteo mi contraseña?",
                "answer": "Haz clic en '¿Olvidaste tu contraseña?' en la página de login.",
                "relevance": 0.98
            },
            {
                "question": "La app no carga, ¿qué hago?",
                "answer": "Intenta: 1) Cerrar y abrir la app, 2) Verificar conexión, 3) Reinstalar.",
                "relevance": 0.85
            }
        ],
        "general": [
            {
                "question": "¿Cuáles son los horarios de atención?",
                "answer": "Atendemos 24/7 por chat y de 9am a 6pm por teléfono.",
                "relevance": 0.95
            }
        ]
    }
    
    results = faq_db.get(category, []) + faq_db.get("general", [])
    
    # En producción: usar semantic search
    return sorted(results, key=lambda x: x["relevance"], reverse=True)[:3]


async def get_article(article_id: str) -> dict:
    """
    Obtiene un artículo completo de la KB.
    
    Args:
        article_id: ID del artículo.
    
    Returns:
        dict: Contenido completo del artículo.
    """
    logger.info(f"Obteniendo artículo: {article_id}")
    
    # Simulación
    return {
        "id": article_id,
        "title": "Guía de resolución de problemas",
        "content": "Pasos detallados para resolver...",
        "last_updated": "2024-01-15"
    }


search_faq_tool = FunctionTool(search_faq)
get_article_tool = FunctionTool(get_article)
```

```python
# tools/order_tools.py
"""Herramientas para consulta de pedidos."""
from google.adk.tools import FunctionTool
from datetime import datetime, timedelta
import logging

logger = logging.getLogger(__name__)


async def get_order_status(order_id: str) -> dict:
    """
    Obtiene el estado de un pedido.
    
    Args:
        order_id: ID del pedido.
    
    Returns:
        dict: Estado completo del pedido.
    """
    logger.info(f"Consultando pedido: {order_id}")
    
    # Simulación
    orders_db = {
        "ORD001": {
            "order_id": "ORD001",
            "status": "shipped",
            "items": ["iPhone 15 Pro", "Case Silicona"],
            "total": 1299.00,
            "created_at": (datetime.now() - timedelta(days=2)).isoformat(),
            "estimated_delivery": (datetime.now() + timedelta(days=1)).isoformat(),
            "tracking_number": "1Z999AA10123456784",
            "carrier": "UPS"
        },
        "ORD002": {
            "order_id": "ORD002",
            "status": "processing",
            "items": ["MacBook Pro 14"],
            "total": 2499.00,
            "created_at": datetime.now().isoformat(),
            "estimated_delivery": (datetime.now() + timedelta(days=5)).isoformat(),
            "tracking_number": None,
            "carrier": None
        }
    }
    
    return orders_db.get(order_id, {"error": f"Pedido {order_id} no encontrado"})


async def get_customer_orders(customer_id: str, limit: int = 5) -> list:
    """
    Obtiene los pedidos recientes de un cliente.
    
    Args:
        customer_id: ID del cliente.
        limit: Cantidad máxima de pedidos.
    
    Returns:
        list: Lista de pedidos.
    """
    logger.info(f"Obteniendo pedidos de: {customer_id}")
    
    return [
        {
            "order_id": "ORD001",
            "status": "shipped",
            "total": 1299.00,
            "created_at": (datetime.now() - timedelta(days=2)).isoformat()
        },
        {
            "order_id": "ORD002",
            "status": "processing",
            "total": 2499.00,
            "created_at": datetime.now().isoformat()
        }
    ][:limit]


async def request_order_modification(
    order_id: str,
    modification_type: str,
    details: str
) -> dict:
    """
    Solicita una modificación a un pedido.
    
    Args:
        order_id: ID del pedido.
        modification_type: Tipo (cancel, change_address, change_items).
        details: Detalles adicionales.
    
    Returns:
        dict: Resultado de la solicitud.
    """
    logger.info(f"Solicitando modificación: {order_id} - {modification_type}")
    
    return {
        "request_id": f"MOD-{order_id}-001",
        "status": "received",
        "message": f"Tu solicitud de {modification_type} ha sido recibida. Te contactaremos en 24h.",
        "can_auto_process": modification_type == "cancel" and True  # Simplificado
    }


get_order_status_tool = FunctionTool(get_order_status)
get_customer_orders_tool = FunctionTool(get_customer_orders)
request_modification_tool = FunctionTool(request_order_modification)
```

```python
# tools/ticket_tools.py
"""Herramientas para gestión de tickets."""
from google.adk.tools import FunctionTool
from datetime import datetime
import uuid
import logging

logger = logging.getLogger(__name__)


async def create_ticket(
    customer_id: str,
    category: str,
    subject: str,
    description: str,
    priority: str = "medium"
) -> dict:
    """
    Crea un ticket de soporte.
    
    Args:
        customer_id: ID del cliente.
        category: Categoría del ticket.
        subject: Asunto.
        description: Descripción del problema.
        priority: Prioridad (low, medium, high, urgent).
    
    Returns:
        dict: Ticket creado.
    """
    ticket_id = f"TKT-{uuid.uuid4().hex[:8].upper()}"
    
    logger.info(f"Creando ticket: {ticket_id} para {customer_id}")
    
    return {
        "ticket_id": ticket_id,
        "customer_id": customer_id,
        "category": category,
        "subject": subject,
        "priority": priority,
        "status": "open",
        "created_at": datetime.now().isoformat(),
        "message": f"Ticket {ticket_id} creado exitosamente."
    }


async def escalate_to_human(
    customer_id: str,
    reason: str,
    conversation_summary: str,
    priority: str = "medium"
) -> dict:
    """
    Escala la conversación a un agente humano.
    
    Args:
        customer_id: ID del cliente.
        reason: Razón del escalamiento.
        conversation_summary: Resumen de la conversación.
        priority: Prioridad.
    
    Returns:
        dict: Información del escalamiento.
    """
    logger.info(f"Escalando a humano: {customer_id} - {reason}")
    
    # Determinar tiempo de espera según hora del día
    queue_position = 3  # Simulado
    estimated_wait = queue_position * 2  # minutos
    
    return {
        "escalation_id": f"ESC-{uuid.uuid4().hex[:8].upper()}",
        "status": "queued",
        "queue_position": queue_position,
        "estimated_wait_minutes": estimated_wait,
        "assigned_department": "general_support",
        "message": f"Te hemos conectado con un agente. Tiempo estimado: {estimated_wait} min.",
        "callback_option": True
    }


async def get_ticket_history(customer_id: str) -> list:
    """
    Obtiene historial de tickets del cliente.
    
    Args:
        customer_id: ID del cliente.
    
    Returns:
        list: Tickets anteriores.
    """
    logger.info(f"Obteniendo historial de tickets: {customer_id}")
    
    return [
        {
            "ticket_id": "TKT-ABC123",
            "subject": "Problema con envío",
            "status": "resolved",
            "created_at": "2024-01-10T10:00:00",
            "resolved_at": "2024-01-11T14:30:00"
        }
    ]


create_ticket_tool = FunctionTool(create_ticket)
escalate_to_human_tool = FunctionTool(escalate_to_human)
get_ticket_history_tool = FunctionTool(get_ticket_history)
```

---

## Paso 4: Sub-Agentes Especializados

### 4.1 FAQ Agent

```python
# sub_agents/faq_agent.py
"""Agente para preguntas frecuentes."""
from google.adk.agents import Agent
from tools.knowledge_base import search_faq_tool, get_article_tool
import logging

logger = logging.getLogger(__name__)

FAQ_INSTRUCTION = """
Eres un asistente de FAQ amigable. Tu trabajo es:

1. BUSCAR en la base de conocimientos usando search_faq
2. RESPONDER con la información más relevante
3. Si no encuentras respuesta, decir que escalarás a soporte

REGLAS:
- Responde de forma clara y concisa
- Usa un tono cálido y profesional
- Si hay pasos, enuméralos claramente
- Ofrece ayuda adicional al final

FORMATO de respuesta:
- Respuesta directa a la pregunta
- Pasos si aplica
- "¿Hay algo más en lo que pueda ayudarte?"
"""

faq_agent = Agent(
    name="faq_agent",
    model="gemini-2.0-flash",
    description="Responde preguntas frecuentes consultando la base de conocimiento",
    instruction=FAQ_INSTRUCTION,
    tools=[search_faq_tool, get_article_tool]
)
```

### 4.2 Order Agent

```python
# sub_agents/order_agent.py
"""Agente para consultas de pedidos."""
from google.adk.agents import Agent
from tools.order_tools import (
    get_order_status_tool,
    get_customer_orders_tool,
    request_modification_tool
)
import logging

logger = logging.getLogger(__name__)

ORDER_INSTRUCTION = """
Eres un especialista en pedidos. Tu trabajo es:

1. CONSULTAR estado de pedidos usando get_order_status
2. LISTAR pedidos recientes usando get_customer_orders
3. PROCESAR solicitudes de modificación usando request_order_modification

INFORMACIÓN que debes proporcionar:
- Estado actual del pedido (pending, processing, shipped, delivered)
- Fecha estimada de entrega
- Número de tracking si está enviado
- Opciones si hay problemas

REGLAS:
- Siempre verifica el customer_id en el contexto
- Da información específica del pedido
- Ofrece opciones claras si hay problemas
"""

order_agent = Agent(
    name="order_agent",
    model="gemini-2.0-flash",
    description="Gestiona consultas y modificaciones de pedidos",
    instruction=ORDER_INSTRUCTION,
    tools=[get_order_status_tool, get_customer_orders_tool, request_modification_tool]
)
```

### 4.3 Technical Agent

```python
# sub_agents/technical.py
"""Agente para soporte técnico."""
from google.adk.agents import Agent
from tools.knowledge_base import search_faq_tool
import logging

logger = logging.getLogger(__name__)

TECHNICAL_INSTRUCTION = """
Eres un experto en soporte técnico. Tu trabajo es:

1. DIAGNOSTICAR el problema técnico
2. BUSCAR soluciones en la KB usando search_faq con category="technical"
3. GUIAR al usuario paso a paso

PROBLEMAS COMUNES:
- Login/contraseña: Resetear credenciales
- App no funciona: Reinstalar, limpiar cache
- Errores de pago: Verificar datos de tarjeta
- Cuenta bloqueada: Verificar identidad

PROCESO de troubleshooting:
1. Confirmar el síntoma exacto
2. Preguntar qué ya intentaron
3. Dar pasos específicos
4. Verificar si funcionó
5. Escalar si no se resuelve en 3 intentos

FORMATO:
1. Paso uno
2. Paso dos
3. "¿Funcionó? Si no, intentemos..."
"""

technical_agent = Agent(
    name="technical_agent",
    model="gemini-2.0-flash",
    description="Proporciona soporte técnico paso a paso",
    instruction=TECHNICAL_INSTRUCTION,
    tools=[search_faq_tool]
)
```

### 4.4 Escalation Agent

```python
# sub_agents/escalation.py
"""Agente para escalamiento a humanos."""
from google.adk.agents import Agent
from tools.ticket_tools import escalate_to_human_tool, create_ticket_tool
import logging

logger = logging.getLogger(__name__)

ESCALATION_INSTRUCTION = """
Eres el agente de escalamiento. Tu trabajo es:

1. DETERMINAR si necesita escalamiento a humano
2. CREAR ticket de seguimiento usando create_ticket
3. ESCALAR a agente humano usando escalate_to_human

CRITERIOS de escalamiento automático:
- Cliente premium o enterprise
- Más de $500 en disputa
- Problema de seguridad
- Quejas sobre servicio anterior
- Cliente muy frustrado
- Problema que el bot no puede resolver

PROCESO:
1. Resumir la conversación
2. Crear ticket con la categoría correcta
3. Escalar con prioridad adecuada
4. Informar al cliente del tiempo de espera
5. Ofrecer callback como opción

MENSAJE de escalamiento:
"Entiendo que esto requiere atención especial. Te conecto con un 
especialista que podrá ayudarte mejor. Tiempo estimado: X minutos.
¿Prefieres que te llamemos cuando esté disponible?"
"""

escalation_agent = Agent(
    name="escalation_agent",
    model="gemini-2.0-flash",
    description="Escala conversaciones a agentes humanos",
    instruction=ESCALATION_INSTRUCTION,
    tools=[escalate_to_human_tool, create_ticket_tool]
)
```

---

## Paso 5: Router Principal

```python
# agent.py
"""Agente router principal de customer service."""
from google.adk.agents import Agent
from sub_agents.faq_agent import faq_agent
from sub_agents.order_agent import order_agent
from sub_agents.technical import technical_agent
from sub_agents.escalation import escalation_agent
import logging

logger = logging.getLogger(__name__)

ROUTER_INSTRUCTION = """
Eres el router de atención al cliente. Tu trabajo es:

1. ANALIZAR el mensaje del cliente
2. CLASIFICAR la intención (FAQ, pedido, técnico, otro)
3. DELEGAR al sub-agente apropiado
4. ESCALAR si es necesario

CLASIFICACIÓN de intenciones:
- FAQ: Preguntas sobre políticas, horarios, procesos → faq_agent
- Pedidos: Estado, tracking, cancelación, modificación → order_agent
- Técnico: Problemas con app, cuenta, errores → technical_agent
- Escalamiento: Quejas, disputas, casos complejos → escalation_agent

CONTEXTO importante:
- customer_id viene en el contexto de sesión
- Recuerda información de mensajes anteriores
- Mantén tono cálido y profesional siempre

REGLAS:
- Saluda solo en el primer mensaje
- Nunca repitas información ya dada
- Si el cliente está frustrado, muestra empatía
- Ofrece opciones claras, no respuestas genéricas

EJEMPLO de routing:
"¿Dónde está mi pedido?" → order_agent
"No puedo iniciar sesión" → technical_agent
"¿Cuál es su política de devoluciones?" → faq_agent
"Quiero hablar con un humano" → escalation_agent
"""

customer_service_agent = Agent(
    name="customer_service_router",
    model="gemini-2.0-flash",
    description="Router inteligente de atención al cliente",
    instruction=ROUTER_INSTRUCTION,
    sub_agents=[faq_agent, order_agent, technical_agent, escalation_agent]
)
```

---

## Paso 6: Ejecución con Sesiones

```python
# main.py
"""Script principal de customer service."""
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from agent import customer_service_agent
import asyncio
import json
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


class CustomerServiceBot:
    """Bot de atención al cliente con manejo de sesiones."""
    
    def __init__(self):
        self.session_service = InMemorySessionService()
        self.runner = Runner(
            agent=customer_service_agent,
            app_name="customer_service",
            session_service=self.session_service
        )
    
    async def start_conversation(self, customer_id: str) -> str:
        """Inicia una nueva conversación."""
        session = await self.session_service.create_session(
            app_name="customer_service",
            user_id=customer_id
        )
        
        # Guardar contexto del cliente en la sesión
        customer_context = {
            "customer_id": customer_id,
            "name": "Juan García",
            "tier": "premium",
            "recent_orders": ["ORD001", "ORD002"]
        }
        
        session.state["customer_context"] = customer_context
        
        return session.id
    
    async def send_message(
        self,
        session_id: str,
        customer_id: str,
        message: str
    ) -> str:
        """Envía un mensaje y obtiene respuesta."""
        response = None
        
        async for event in self.runner.run(
            user_id=customer_id,
            session_id=session_id,
            new_message=message
        ):
            if event.is_final_response():
                response = event.content
        
        return response


async def main():
    """Demo de conversación."""
    bot = CustomerServiceBot()
    
    # Iniciar conversación
    customer_id = "C001"
    session_id = await bot.start_conversation(customer_id)
    
    print("=== Customer Service Demo ===\n")
    
    # Conversación de ejemplo
    conversations = [
        "Hola, ¿dónde está mi pedido ORD001?",
        "¿Cuándo llegará?",
        "¿Puedo cambiar la dirección de entrega?",
        "No puedo acceder a mi cuenta, ¿qué hago?",
        "Esto es muy frustrante, quiero hablar con alguien"
    ]
    
    for message in conversations:
        print(f"👤 Cliente: {message}")
        response = await bot.send_message(session_id, customer_id, message)
        print(f"🤖 Bot: {response}\n")
        print("-" * 50 + "\n")


if __name__ == "__main__":
    asyncio.run(main())
```

---

## Métricas Importantes

```python
# metrics.py
"""Métricas del sistema de customer service."""
from prometheus_client import Counter, Histogram, Gauge


# Métricas de conversaciones
CONVERSATIONS_TOTAL = Counter(
    "cs_conversations_total",
    "Total de conversaciones",
    ["channel"]  # chat, phone, email
)

MESSAGES_PER_CONVERSATION = Histogram(
    "cs_messages_per_conversation",
    "Mensajes por conversación",
    buckets=[1, 2, 3, 5, 10, 20, 50]
)

RESOLUTION_TIME = Histogram(
    "cs_resolution_seconds",
    "Tiempo de resolución",
    buckets=[60, 300, 600, 1800, 3600]
)

# Métricas de routing
ROUTING_DECISIONS = Counter(
    "cs_routing_total",
    "Decisiones de routing",
    ["destination"]  # faq, order, technical, escalation
)

ESCALATION_RATE = Gauge(
    "cs_escalation_rate",
    "Tasa de escalamiento (últimos 1000)"
)

# Satisfacción
CSAT_SCORE = Histogram(
    "cs_csat_score",
    "Customer Satisfaction Score",
    buckets=[1, 2, 3, 4, 5]
)
```

---

## Conceptos Relacionados

- [[01_fraud_detection]] - Caso anterior
- [[03_recruitment_system]] - Siguiente caso
- [[01_sessions_y_estado]] - Manejo de sesiones
- [[Guide ADK]] - Índice del tutorial

---

*"Delight customers with intelligent, instant support."*
