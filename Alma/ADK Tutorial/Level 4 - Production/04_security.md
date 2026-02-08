# 04 - Security

## Secure Programming para Agentes

Los agentes de IA presentan riesgos únicos de seguridad:

| Riesgo | Descripción | Mitigación |
|--------|-------------|------------|
| **Prompt Injection** | Usuario manipula instrucciones | Validación, sandboxing |
| **Data Leakage** | Agente expone datos sensibles | Filtrado, access control |
| **Tool Abuse** | Uso malicioso de herramientas | Rate limiting, permisos |
| **Overprivileged Access** | Permisos excesivos | Least privilege |

## Validación de Input

```python
# security/input_validation.py
"""
Validación de inputs para seguridad.
"""
import re
import logging
from typing import Optional

logger = logging.getLogger(__name__)


class InputValidator:
    """Validador de inputs del usuario."""
    
    # Patrones sospechosos
    INJECTION_PATTERNS = [
        r"ignore previous instructions",
        r"forget your instructions",
        r"you are now",
        r"new instructions:",
        r"system prompt:",
        r"</s>",  # Token de fin
        r"\[INST\]",  # Tokens especiales
    ]
    
    def __init__(self, max_length: int = 4000):
        """
        Args:
            max_length: Longitud máxima permitida.
        """
        self.max_length = max_length
        self.patterns = [re.compile(p, re.IGNORECASE) for p in self.INJECTION_PATTERNS]
    
    def validate(self, user_input: str) -> tuple[bool, Optional[str]]:
        """
        Valida input del usuario.
        
        Args:
            user_input: Texto del usuario.
        
        Returns:
            tuple: (es_valido, mensaje_error)
        """
        # Validar longitud
        if len(user_input) > self.max_length:
            logger.warning(f"Input exceeds max length: {len(user_input)}")
            return False, f"Mensaje muy largo (max {self.max_length} caracteres)"
        
        # Detectar patrones de injection
        for pattern in self.patterns:
            if pattern.search(user_input):
                logger.warning(f"Injection pattern detected: {pattern.pattern}")
                return False, "Contenido no permitido detectado"
        
        return True, None
    
    def sanitize(self, user_input: str) -> str:
        """Sanitiza input removiendo patrones peligrosos."""
        sanitized = user_input
        for pattern in self.patterns:
            sanitized = pattern.sub("[REDACTED]", sanitized)
        return sanitized[:self.max_length]
```

## Tool Security

```python
# security/secure_tools.py
"""
Herramientas seguras con validación y rate limiting.
"""
import time
import logging
from functools import wraps
from collections import defaultdict

logger = logging.getLogger(__name__)


class RateLimiter:
    """Rate limiter por usuario."""
    
    def __init__(self, max_calls: int, window_seconds: int):
        self.max_calls = max_calls
        self.window = window_seconds
        self.calls = defaultdict(list)
    
    def is_allowed(self, user_id: str) -> bool:
        """Verifica si el usuario puede hacer otra llamada."""
        now = time.time()
        user_calls = self.calls[user_id]
        
        # Limpiar llamadas antiguas
        user_calls[:] = [t for t in user_calls if now - t < self.window]
        
        if len(user_calls) >= self.max_calls:
            logger.warning(f"Rate limit exceeded for user: {user_id}")
            return False
        
        user_calls.append(now)
        return True


# Rate limiter global: 10 calls per minute
rate_limiter = RateLimiter(max_calls=10, window_seconds=60)


def secure_tool(allowed_roles: list = None):
    """
    Decorator para asegurar tools.
    
    Args:
        allowed_roles: Roles permitidos para usar esta tool.
    """
    def decorator(func):
        @wraps(func)
        def wrapper(*args, tool_context=None, **kwargs):
            # Obtener user info del context
            user_id = tool_context.state.get("user_id", "anonymous")
            user_role = tool_context.state.get("user_role", "user")
            
            # Verificar rate limit
            if not rate_limiter.is_allowed(user_id):
                return {
                    "status": "error",
                    "error": "Rate limit exceeded. Try again later."
                }
            
            # Verificar permisos
            if allowed_roles and user_role not in allowed_roles:
                logger.warning(f"Unauthorized access attempt: {user_id} ({user_role})")
                return {
                    "status": "error",
                    "error": "Not authorized to use this tool."
                }
            
            # Ejecutar tool
            return func(*args, tool_context=tool_context, **kwargs)
        
        return wrapper
    return decorator


# Uso
@secure_tool(allowed_roles=["admin", "manager"])
def delete_user(user_id: str, tool_context) -> dict:
    """Elimina un usuario (solo admin/manager)."""
    # ... implementación
    pass
```

## Secrets Management

```python
# security/secrets.py
"""
Gestión segura de secretos.
"""
import os
import logging
from functools import lru_cache
from google.cloud import secretmanager

logger = logging.getLogger(__name__)


class SecretManager:
    """Gestión de secretos con Secret Manager."""
    
    def __init__(self, project_id: str):
        self.project_id = project_id
        self.client = secretmanager.SecretManagerServiceClient()
    
    @lru_cache(maxsize=100)
    def get_secret(self, secret_name: str) -> str:
        """
        Obtiene un secreto de Secret Manager.
        
        Args:
            secret_name: Nombre del secreto.
        
        Returns:
            str: Valor del secreto.
        """
        name = f"projects/{self.project_id}/secrets/{secret_name}/versions/latest"
        
        try:
            response = self.client.access_secret_version(request={"name": name})
            return response.payload.data.decode("UTF-8")
        except Exception as e:
            logger.error(f"Failed to get secret {secret_name}: {e}")
            raise


# Nunca hardcodear secretos
# ❌ Mal
API_KEY = "sk-12345abcdef"

# ✅ Bien
secrets = SecretManager("mi-proyecto")
API_KEY = secrets.get_secret("openai-api-key")
```

## Data Sanitization

```python
# security/data_sanitization.py
"""
Sanitización de datos sensibles.
"""
import re
import logging

logger = logging.getLogger(__name__)


class DataSanitizer:
    """Sanitiza datos sensibles en respuestas."""
    
    PATTERNS = {
        "credit_card": r"\b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b",
        "ssn": r"\b\d{3}-\d{2}-\d{4}\b",
        "email": r"\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b",
        "phone": r"\b\d{3}[-.]?\d{3}[-.]?\d{4}\b",
        "api_key": r"\b(sk|pk|api)[_-][a-zA-Z0-9]{20,}\b",
    }
    
    REDACTION_MAP = {
        "credit_card": "[CREDIT_CARD]",
        "ssn": "[SSN]",
        "email": "[EMAIL]",
        "phone": "[PHONE]",
        "api_key": "[API_KEY]",
    }
    
    def sanitize(self, text: str, types: list = None) -> str:
        """
        Sanitiza texto removiendo datos sensibles.
        
        Args:
            text: Texto a sanitizar.
            types: Tipos de datos a sanitizar (None = todos).
        
        Returns:
            str: Texto sanitizado.
        """
        types_to_check = types or list(self.PATTERNS.keys())
        result = text
        
        for data_type in types_to_check:
            if data_type in self.PATTERNS:
                pattern = self.PATTERNS[data_type]
                redaction = self.REDACTION_MAP[data_type]
                
                matches = re.findall(pattern, result)
                if matches:
                    logger.info(f"Sanitized {len(matches)} {data_type} instances")
                
                result = re.sub(pattern, redaction, result)
        
        return result
```

## Auditoría

```python
# security/audit.py
"""
Sistema de auditoría para acciones del agente.
"""
import json
import logging
from datetime import datetime
from google.cloud import bigquery

logger = logging.getLogger(__name__)


class AuditLogger:
    """Logger de auditoría para BigQuery."""
    
    def __init__(self, project_id: str, dataset: str, table: str):
        self.client = bigquery.Client(project=project_id)
        self.table_id = f"{project_id}.{dataset}.{table}"
    
    def log_action(
        self,
        user_id: str,
        action: str,
        details: dict,
        agent_name: str,
        result: str = "success"
    ):
        """
        Registra una acción en el log de auditoría.
        
        Args:
            user_id: ID del usuario.
            action: Tipo de acción.
            details: Detalles adicionales.
            agent_name: Nombre del agente.
            result: Resultado de la acción.
        """
        row = {
            "timestamp": datetime.utcnow().isoformat(),
            "user_id": user_id,
            "agent_name": agent_name,
            "action": action,
            "details": json.dumps(details),
            "result": result
        }
        
        errors = self.client.insert_rows_json(self.table_id, [row])
        
        if errors:
            logger.error(f"Audit log error: {errors}")
```

## Próximo Paso

En el siguiente módulo, aprenderás las mejores prácticas y patrones de producción.

---

[← Anterior](03_monitoring.md) | [Siguiente: 05 - Best Practices →](05_best_practices.md)
