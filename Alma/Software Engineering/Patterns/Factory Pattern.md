# Factory Pattern 🏭

> Patrón creacional para instanciar objetos sin exponer lógica.

---

## Problema

```python
# ❌ Código acoplado a implementaciones concretas
class NotificationService:
    def send(self, message: str, channel: str):
        if channel == "email":
            # Crear cliente email
            client = EmailClient(smtp_server, port, user, password)
            client.send(message)
        elif channel == "sms":
            # Crear cliente SMS
            client = TwilioClient(account_sid, auth_token)
            client.send(message)
        elif channel == "slack":
            # Crear cliente Slack
            client = SlackClient(webhook_url)
            client.send(message)
```

---

## Solución: Simple Factory

```python
# factory.py
"""Simple factory para notificaciones."""
from abc import ABC, abstractmethod
import logging

logger = logging.getLogger(__name__)


class Notifier(ABC):
    """Interfaz de notificador."""
    
    @abstractmethod
    def send(self, message: str) -> bool:
        """Envía notificación."""
        pass


class EmailNotifier(Notifier):
    def __init__(self, smtp_server: str, port: int):
        self.smtp_server = smtp_server
        self.port = port
    
    def send(self, message: str) -> bool:
        logger.info(f"Sending email: {message}")
        return True


class SMSNotifier(Notifier):
    def __init__(self, phone_number: str):
        self.phone = phone_number
    
    def send(self, message: str) -> bool:
        logger.info(f"Sending SMS to {self.phone}: {message}")
        return True


class SlackNotifier(Notifier):
    def __init__(self, webhook_url: str):
        self.webhook = webhook_url
    
    def send(self, message: str) -> bool:
        logger.info(f"Sending Slack: {message}")
        return True


class NotifierFactory:
    """Factory de notificadores."""
    
    @staticmethod
    def create(channel: str, **kwargs) -> Notifier:
        factories = {
            "email": lambda: EmailNotifier(
                kwargs.get("smtp_server", "localhost"),
                kwargs.get("port", 587)
            ),
            "sms": lambda: SMSNotifier(kwargs.get("phone")),
            "slack": lambda: SlackNotifier(kwargs.get("webhook")),
        }
        
        factory = factories.get(channel)
        if not factory:
            raise ValueError(f"Unknown channel: {channel}")
        
        return factory()


# Uso limpio
notifier = NotifierFactory.create("email", smtp_server="smtp.gmail.com")
notifier.send("Hello!")
```

---

## Abstract Factory

```python
# abstract_factory.py
"""Abstract factory para UI cross-platform."""
from abc import ABC, abstractmethod


# Productos
class Button(ABC):
    @abstractmethod
    def render(self) -> str:
        pass


class TextField(ABC):
    @abstractmethod
    def render(self) -> str:
        pass


# Productos concretos iOS
class iOSButton(Button):
    def render(self) -> str:
        return "<UIButton>Click</UIButton>"


class iOSTextField(TextField):
    def render(self) -> str:
        return "<UITextField/>"


# Productos concretos Android
class AndroidButton(Button):
    def render(self) -> str:
        return "<Button android:text='Click'/>"


class AndroidTextField(TextField):
    def render(self) -> str:
        return "<EditText/>"


# Abstract Factory
class UIFactory(ABC):
    @abstractmethod
    def create_button(self) -> Button:
        pass
    
    @abstractmethod
    def create_text_field(self) -> TextField:
        pass


class iOSFactory(UIFactory):
    def create_button(self) -> Button:
        return iOSButton()
    
    def create_text_field(self) -> TextField:
        return iOSTextField()


class AndroidFactory(UIFactory):
    def create_button(self) -> Button:
        return AndroidButton()
    
    def create_text_field(self) -> TextField:
        return AndroidTextField()


# Uso
def create_ui(factory: UIFactory):
    return {
        "button": factory.create_button(),
        "input": factory.create_text_field()
    }

ios_ui = create_ui(iOSFactory())
android_ui = create_ui(AndroidFactory())
```

---

## Cuándo Usar

| Usar Factory | No Usar |
|--------------|---------|
| Múltiples implementaciones | Una sola implementación |
| Lógica de creación compleja | Instanciación simple |
| Desacoplamiento necesario | Acoplamiento aceptable |
| Testing con mocks | Sin necesidad de tests |

---

## Conceptos Relacionados

- [[Strategy Pattern]] - Comportamiento intercambiable
- [[Dependency Inversion Principle]] - Abstracciones
- [[Clean Architecture]] - Inyección de dependencias
- [[Software Engineering]] - Índice principal

---

*"Create objects without exposing instantiation logic."*
