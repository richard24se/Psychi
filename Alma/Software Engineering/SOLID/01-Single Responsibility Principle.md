# Single Responsibility Principle (SRP) 🎯

> "Una clase debe tener una, y solo una, razón para cambiar." - Robert C. Martin

---

## Contenido

1. [El Principio](#el-principio)
2. [El Problema](#el-problema)
3. [La Solución](#la-solución)
4. [Ejemplos Prácticos](#ejemplos-prácticos)
5. [Señales de Violación](#señales-de-violación)

---

## El Principio

**SRP** establece que cada módulo o clase debe ser responsable de una única parte de la funcionalidad del software.

```
┌─────────────────────────────────────────────────────────────┐
│                    SIN SRP (God Class)                      │
├─────────────────────────────────────────────────────────────┤
│  UserManager                                                │
│  ├── createUser()      ─── Lógica de negocio               │
│  ├── saveToDatabase()  ─── Persistencia                    │
│  ├── sendEmail()       ─── Notificaciones                  │
│  ├── validateInput()   ─── Validación                      │
│  └── generateReport()  ─── Reportes                        │
│                                                             │
│  5 razones para cambiar = 5 responsabilidades              │
└─────────────────────────────────────────────────────────────┘

                          ▼ Refactor ▼

┌─────────────────────────────────────────────────────────────┐
│                      CON SRP                                │
├─────────────────────────────────────────────────────────────┤
│  UserService         ─── Solo lógica de negocio            │
│  UserRepository      ─── Solo persistencia                 │
│  EmailService        ─── Solo notificaciones               │
│  UserValidator       ─── Solo validación                   │
│  UserReportGenerator ─── Solo reportes                     │
│                                                             │
│  Cada clase = 1 responsabilidad = 1 razón para cambiar     │
└─────────────────────────────────────────────────────────────┘
```

---

## El Problema

### ❌ Violación de SRP

```python
# user_manager.py
"""Clase que viola SRP - hace demasiadas cosas."""
import logging
import smtplib
from typing import Optional

logger = logging.getLogger(__name__)


class UserManager:
    """
    God Class: maneja usuarios, BD, emails y validación.
    
    PROBLEMA: Esta clase tiene múltiples razones para cambiar:
    - Cambios en lógica de usuarios
    - Cambios en base de datos
    - Cambios en sistema de emails
    - Cambios en reglas de validación
    """
    
    def __init__(self, db_connection, smtp_server: str):
        self.db = db_connection
        self.smtp = smtp_server
    
    def create_user(self, email: str, name: str) -> dict:
        """Crea usuario - mezcla validación, BD y email."""
        # Responsabilidad 1: Validación
        if not email or "@" not in email:
            raise ValueError("Email inválido")
        if len(name) < 2:
            raise ValueError("Nombre muy corto")
        
        # Responsabilidad 2: Persistencia
        user_id = self.db.execute(
            "INSERT INTO users (email, name) VALUES (?, ?)",
            (email, name)
        )
        
        # Responsabilidad 3: Notificación
        self._send_welcome_email(email)
        
        # Responsabilidad 4: Logging/Auditoría
        logger.info(f"Usuario creado: {email}")
        
        return {"id": user_id, "email": email, "name": name}
    
    def _send_welcome_email(self, email: str):
        """Envía email - otra responsabilidad mezclada."""
        server = smtplib.SMTP(self.smtp)
        server.sendmail("noreply@app.com", email, "Bienvenido!")
        server.quit()
```

---

## La Solución

### ✅ Aplicando SRP

```python
# validators/user_validator.py
"""Validador de usuarios - solo validación."""
from dataclasses import dataclass
from typing import List
import logging

logger = logging.getLogger(__name__)


@dataclass
class ValidationResult:
    """Resultado de validación."""
    is_valid: bool
    errors: List[str]


class UserValidator:
    """
    Valida datos de usuario.
    
    Responsabilidad única: Validar input de usuarios.
    """
    
    def validate(self, email: str, name: str) -> ValidationResult:
        """
        Valida email y nombre.
        
        Args:
            email: Email del usuario.
            name: Nombre del usuario.
        
        Returns:
            ValidationResult: Resultado con errores si los hay.
        """
        errors = []
        
        if not email or "@" not in email:
            errors.append("Email inválido")
        
        if not name or len(name) < 2:
            errors.append("Nombre debe tener al menos 2 caracteres")
        
        logger.debug(f"Validación completada: {len(errors)} errores")
        return ValidationResult(is_valid=len(errors) == 0, errors=errors)
```

```python
# repositories/user_repository.py
"""Repositorio de usuarios - solo persistencia."""
from typing import Optional
from dataclasses import dataclass
import logging

logger = logging.getLogger(__name__)


@dataclass
class User:
    """Entidad de usuario."""
    id: int
    email: str
    name: str


class UserRepository:
    """
    Maneja persistencia de usuarios.
    
    Responsabilidad única: CRUD de usuarios en BD.
    """
    
    def __init__(self, db_connection):
        self.db = db_connection
    
    def save(self, email: str, name: str) -> User:
        """
        Guarda usuario en base de datos.
        
        Args:
            email: Email del usuario.
            name: Nombre del usuario.
        
        Returns:
            User: Usuario creado con ID.
        """
        user_id = self.db.execute(
            "INSERT INTO users (email, name) VALUES (?, ?)",
            (email, name)
        )
        logger.info(f"Usuario guardado con ID: {user_id}")
        return User(id=user_id, email=email, name=name)
    
    def find_by_id(self, user_id: int) -> Optional[User]:
        """Busca usuario por ID."""
        row = self.db.query("SELECT * FROM users WHERE id = ?", user_id)
        return User(**row) if row else None
```

```python
# services/notification_service.py
"""Servicio de notificaciones - solo emails."""
import smtplib
import logging
from typing import Protocol

logger = logging.getLogger(__name__)


class NotificationService(Protocol):
    """Interface para servicios de notificación."""
    
    def send_welcome(self, email: str) -> None:
        """Envía mensaje de bienvenida."""
        ...


class EmailNotificationService:
    """
    Envía notificaciones por email.
    
    Responsabilidad única: Enviar emails.
    """
    
    def __init__(self, smtp_server: str, smtp_port: int = 587):
        self.smtp_server = smtp_server
        self.smtp_port = smtp_port
    
    def send_welcome(self, email: str) -> None:
        """
        Envía email de bienvenida.
        
        Args:
            email: Dirección del destinatario.
        """
        logger.info(f"Enviando email de bienvenida a: {email}")
        
        with smtplib.SMTP(self.smtp_server, self.smtp_port) as server:
            server.sendmail(
                from_addr="noreply@app.com",
                to_addrs=[email],
                msg="Subject: Bienvenido!\n\nGracias por registrarte."
            )
        
        logger.info(f"Email enviado exitosamente a: {email}")
```

```python
# services/user_service.py
"""Servicio de usuarios - orquesta las operaciones."""
import logging
from typing import Optional
from validators.user_validator import UserValidator
from repositories.user_repository import UserRepository, User
from services.notification_service import NotificationService

logger = logging.getLogger(__name__)


class UserService:
    """
    Orquesta operaciones de usuario.
    
    Responsabilidad única: Coordinar el flujo de creación de usuarios.
    Delega a clases especializadas.
    """
    
    def __init__(
        self,
        validator: UserValidator,
        repository: UserRepository,
        notification: NotificationService
    ):
        self.validator = validator
        self.repository = repository
        self.notification = notification
    
    def create_user(self, email: str, name: str) -> User:
        """
        Crea un nuevo usuario.
        
        Args:
            email: Email del usuario.
            name: Nombre del usuario.
        
        Returns:
            User: Usuario creado.
        
        Raises:
            ValueError: Si la validación falla.
        """
        # Delegar validación
        result = self.validator.validate(email, name)
        if not result.is_valid:
            logger.warning(f"Validación fallida: {result.errors}")
            raise ValueError(", ".join(result.errors))
        
        # Delegar persistencia
        user = self.repository.save(email, name)
        
        # Delegar notificación
        self.notification.send_welcome(email)
        
        logger.info(f"Usuario creado exitosamente: {user.id}")
        return user
```

---

## Señales de Violación

| Señal | Descripción |
|-------|-------------|
| **Clase muy grande** | Más de 200-300 líneas |
| **Muchos imports** | Dependencias de dominios diferentes |
| **"Y" en el nombre** | `UserAndEmailManager` |
| **Múltiples secciones** | Código agrupado por comentarios |
| **Dificultad para testear** | Necesita muchos mocks |
| **Cambios frecuentes** | Se modifica por razones diferentes |

---

## Beneficios

1. **Mantenibilidad**: Cambios aislados a una sola clase
2. **Testabilidad**: Fácil de mockear dependencias
3. **Reusabilidad**: Clases pequeñas son más reutilizables
4. **Legibilidad**: Código más fácil de entender

---

## Conceptos Relacionados

- [[02-Open Closed Principle]] - Siguiente principio SOLID
- [[05-Dependency Inversion Principle]] - Inyección de dependencias
- [[Repository Pattern]] - Patrón de persistencia
- [[Clean Architecture]] - Separación de concerns
- [[Software Engineering]] - Índice principal

---

## Recursos

- [Clean Code - Chapter 10](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
- [SOLID Principles by Uncle Bob](https://blog.cleancoder.com/)

---

*"Gather together those things that change for the same reason, and separate those things that change for different reasons."*
