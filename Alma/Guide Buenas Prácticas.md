# Guía de Buenas Prácticas de Desarrollo 🛡️

Metodologías y herramientas para código de calidad profesional.

---

## Contenido

1. [TDD - Test-Driven Development](#tdd---test-driven-development)
2. [BDD - Behavior-Driven Development](#bdd---behavior-driven-development)
3. [Code Review](#code-review)
4. [Secure Programming](#secure-programming)
5. [SonarQube](#sonarqube)

---

# TDD - Test-Driven Development

## ¿Qué es TDD?

**Test-Driven Development** es una metodología donde escribes tests **antes** del código.

## El Ciclo Red-Green-Refactor

```
      ┌─────────────────┐
      │   1. RED        │  ← Escribe test que FALLA
      │   (test falla)  │
      └────────┬────────┘
               │
      ┌────────▼────────┐
      │   2. GREEN      │  ← Escribe código MÍNIMO para pasar
      │   (test pasa)   │
      └────────┬────────┘
               │
      ┌────────▼────────┐
      │   3. REFACTOR   │  ← Mejora el código sin romper tests
      │   (limpiar)     │
      └────────┬────────┘
               │
               └──────────→ Repetir
```

## Reglas de TDD

1. **No escribas código de producción** sin un test que falle primero
2. **No escribas más test** del necesario para que falle
3. **No escribas más código** del necesario para que el test pase

## Ejemplo Práctico

### Paso 1: RED - Test que falla

```python
# tests/test_calculator.py
"""Tests para calculadora - TDD."""
import pytest
from calculator import Calculator


class TestCalculator:
    """Tests para la clase Calculator."""
    
    def test_add_two_positive_numbers(self):
        """Suma de dos números positivos."""
        calc = Calculator()
        result = calc.add(2, 3)
        assert result == 5
    
    def test_add_negative_numbers(self):
        """Suma con números negativos."""
        calc = Calculator()
        result = calc.add(-1, -1)
        assert result == -2
```

```bash
$ pytest tests/test_calculator.py
# FAILED - Calculator no existe aún
```

### Paso 2: GREEN - Código mínimo

```python
# calculator.py
"""Calculadora simple - implementación TDD."""


class Calculator:
    """Calculadora con operaciones básicas."""
    
    def add(self, a: int, b: int) -> int:
        """
        Suma dos números.
        
        Args:
            a: Primer número.
            b: Segundo número.
        
        Returns:
            int: Suma de a + b.
        """
        return a + b
```

```bash
$ pytest tests/test_calculator.py
# PASSED
```

### Paso 3: REFACTOR - Mejorar

```python
# calculator.py (refactored)
"""Calculadora con validación - TDD refactored."""
from typing import Union

Number = Union[int, float]


class Calculator:
    """Calculadora con operaciones básicas y validación."""
    
    def add(self, a: Number, b: Number) -> Number:
        """
        Suma dos números con validación.
        
        Args:
            a: Primer número.
            b: Segundo número.
        
        Returns:
            Number: Suma de a + b.
        
        Raises:
            TypeError: Si los argumentos no son números.
        """
        self._validate_numbers(a, b)
        return a + b
    
    def _validate_numbers(self, *args) -> None:
        """Valida que todos los argumentos sean números."""
        for arg in args:
            if not isinstance(arg, (int, float)):
                raise TypeError(f"Expected number, got {type(arg).__name__}")
```

## Beneficios de TDD

| Beneficio | Descripción |
|-----------|-------------|
| **Diseño** | Fuerza a pensar en la API antes de implementar |
| **Documentación** | Los tests documentan el comportamiento |
| **Confianza** | Refactorizar sin miedo a romper |
| **Cobertura** | 100% de código testeado por defecto |
| **Bugs** | Se detectan temprano, son más baratos |

---

# BDD - Behavior-Driven Development

## ¿Qué es BDD?

**Behavior-Driven Development** es una extensión de TDD que usa lenguaje natural para definir comportamientos.

## Gherkin: El Lenguaje de BDD

```gherkin
Feature: Descripción de la funcionalidad
  Como [rol]
  Quiero [acción]
  Para [beneficio]

  Scenario: Caso específico
    Given [precondición]
    When [acción]
    Then [resultado esperado]
```

## Ejemplo Completo con Behave

### 1. Feature File

```gherkin
# features/login.feature

Feature: Autenticación de Usuarios
  Como usuario registrado
  Quiero poder iniciar sesión
  Para acceder a mi cuenta

  Background:
    Given la base de datos tiene usuarios registrados

  Scenario: Login exitoso con credenciales válidas
    Given un usuario registrado con email "user@example.com"
    And su contraseña es "SecurePass123"
    When intento iniciar sesión con esas credenciales
    Then debería ver el mensaje "Bienvenido"
    And debería estar autenticado

  Scenario: Login fallido con contraseña incorrecta
    Given un usuario registrado con email "user@example.com"
    When intento iniciar sesión con contraseña "WrongPassword"
    Then debería ver el mensaje "Credenciales inválidas"
    And no debería estar autenticado

  Scenario Outline: Validación de formatos de email
    When intento registrar con email "<email>"
    Then debería ver "<resultado>"

    Examples:
      | email              | resultado        |
      | valid@email.com    | Registro exitoso |
      | invalid-email      | Email inválido   |
      | @nodomain.com      | Email inválido   |
```

### 2. Step Definitions

```python
# features/steps/login_steps.py
"""Step definitions para login."""
from behave import given, when, then


@given('la base de datos tiene usuarios registrados')
def step_setup_database(context):
    context.users = {}
    context.authenticated = False


@given('un usuario registrado con email "{email}"')
def step_user_exists(context, email):
    context.current_email = email
    context.users[email] = {"password": None}


@given('su contraseña es "{password}"')
def step_user_password(context, password):
    context.users[context.current_email]["password"] = password
    context.current_password = password


@when('intento iniciar sesión con esas credenciales')
def step_login_valid(context):
    email = context.current_email
    password = context.current_password
    user = context.users.get(email)
    
    if user and user["password"] == password:
        context.authenticated = True
        context.message = "Bienvenido"
    else:
        context.authenticated = False
        context.message = "Credenciales inválidas"


@when('intento iniciar sesión con contraseña "{password}"')
def step_login_wrong_password(context, password):
    context.authenticated = False
    context.message = "Credenciales inválidas"


@then('debería ver el mensaje "{message}"')
def step_check_message(context, message):
    assert context.message == message, f"Expected '{message}', got '{context.message}'"


@then('debería estar autenticado')
def step_is_authenticated(context):
    assert context.authenticated is True


@then('no debería estar autenticado')
def step_not_authenticated(context):
    assert context.authenticated is False
```

### 3. Ejecutar BDD

```bash
# Instalar behave
pip install behave

# Ejecutar tests
behave features/

# Con más detalle
behave features/ --format pretty
```

## TDD vs BDD

| Aspecto | TDD | BDD |
|---------|-----|-----|
| **Audiencia** | Desarrolladores | Todos (negocio, QA, dev) |
| **Lenguaje** | Código (pytest) | Natural (Gherkin) |
| **Enfoque** | Unidades de código | Comportamiento del sistema |
| **Granularidad** | Funciones/métodos | Features/escenarios |

---

# Code Review

## ¿Por qué Code Review?

- **Calidad**: Detectar bugs antes de producción
- **Conocimiento**: Compartir conocimiento del codebase
- **Estándares**: Mantener consistencia
- **Mentoring**: Enseñar mejores prácticas

## Checklist de Code Review

### Funcionalidad
- [ ] ¿El código hace lo que debería?
- [ ] ¿Maneja casos edge?
- [ ] ¿Tiene tests?

### Legibilidad
- [ ] ¿Los nombres son descriptivos?
- [ ] ¿Hay comentarios donde es necesario?
- [ ] ¿El código es autoexplicativo?

### Diseño
- [ ] ¿Sigue SOLID?
- [ ] ¿DRY (Don't Repeat Yourself)?
- [ ] ¿Single Responsibility?

### Seguridad
- [ ] ¿Se validan inputs?
- [ ] ¿Se manejan errores?
- [ ] ¿No hay secrets hardcodeados?

### Performance
- [ ] ¿Hay queries N+1?
- [ ] ¿Se usa caching donde aplica?
- [ ] ¿Complejidad algorítmica razonable?

## Cómo Dar Feedback

### ✅ Buen Feedback

```markdown
**Sugerencia**: Considera usar `enumerate()` en lugar de 
un contador manual.

```python
# En lugar de:
i = 0
for item in items:
    print(i, item)
    i += 1

# Podrías usar:
for i, item in enumerate(items):
    print(i, item)
```

Esto es más pythónico y menos propenso a errores.
```

### ❌ Mal Feedback

```
"Este código está mal, cambialo"
"No me gusta como está hecho"
```

## Conventional Comments

Prefijos estándar para comentarios de PR:

| Prefijo | Significado | Bloquea PR |
|---------|-------------|------------|
| `praise:` | Algo bien hecho | No |
| `nitpick:` | Preferencia menor | No |
| `suggestion:` | Mejora opcional | No |
| `issue:` | Problema que debe arreglarse | Sí |
| `question:` | Necesito entender | Depende |

```
issue: Esta función no maneja el caso cuando `user` es None

suggestion: Podrías usar f-strings aquí para mejor legibilidad

nitpick: Prefiero snake_case para variables locales

praise: Excelente uso del patrón Strategy aquí 👏
```

---

# Secure Programming

## OWASP Top 10

Los riesgos de seguridad más críticos:

| # | Riesgo | Mitigación |
|---|--------|------------|
| 1 | Broken Access Control | Validar permisos en cada request |
| 2 | Cryptographic Failures | Usar TLS, hashear passwords |
| 3 | Injection | Parametrizar queries, validar input |
| 4 | Insecure Design | Threat modeling, principios seguros |
| 5 | Security Misconfiguration | Hardening, configs seguras |

## Principios de Secure Coding

### 1. Validar Todo Input

```python
# ❌ Vulnerable a injection
def get_user(user_id):
    query = f"SELECT * FROM users WHERE id = {user_id}"
    return db.execute(query)

# ✅ Seguro - parametrizado
def get_user(user_id: int):
    query = "SELECT * FROM users WHERE id = ?"
    return db.execute(query, (user_id,))
```

### 2. Principio de Menor Privilegio

```python
# ❌ Permisos excesivos
class UserService:
    def __init__(self):
        self.db = Database(user="root", password="admin")

# ✅ Permisos mínimos necesarios
class UserService:
    def __init__(self):
        self.db = Database(
            user="app_readonly",
            password=os.getenv("DB_PASSWORD")
        )
```

### 3. Nunca Confiar en el Cliente

```python
# ❌ Confía en input del cliente
@app.post("/transfer")
def transfer(request):
    amount = request.json["amount"]
    from_account = request.json["from_account"]
    # Ejecuta sin validar ownership
    do_transfer(from_account, amount)

# ✅ Valida ownership
@app.post("/transfer")
@require_auth
def transfer(request, current_user):
    amount = request.json["amount"]
    from_account = request.json["from_account"]
    
    # Validar que el usuario es dueño de la cuenta
    if not current_user.owns_account(from_account):
        raise Forbidden("Not your account")
    
    do_transfer(from_account, amount)
```

### 4. Manejar Errores sin Exponer Información

```python
# ❌ Expone información sensible
@app.errorhandler(Exception)
def handle_error(e):
    return {"error": str(e), "trace": traceback.format_exc()}

# ✅ Error genérico + logging interno
@app.errorhandler(Exception)
def handle_error(e):
    logger.error(f"Internal error: {e}", exc_info=True)
    return {"error": "An internal error occurred"}, 500
```

### 5. Secrets Management

```python
# ❌ NUNCA hacer esto
API_KEY = "sk-12345abcdef"
DATABASE_URL = "postgresql://admin:password@localhost/db"

# ✅ Variables de entorno
import os
API_KEY = os.getenv("API_KEY")
DATABASE_URL = os.getenv("DATABASE_URL")

# ✅ Secret Manager (producción)
from google.cloud import secretmanager

def get_secret(name: str) -> str:
    client = secretmanager.SecretManagerServiceClient()
    response = client.access_secret_version(
        request={"name": f"projects/my-project/secrets/{name}/versions/latest"}
    )
    return response.payload.data.decode("UTF-8")
```

---

# SonarQube

## ¿Qué es SonarQube?

**SonarQube** es una plataforma de análisis estático de código que detecta:
- Bugs
- Vulnerabilidades de seguridad
- Code smells
- Deuda técnica
- Cobertura de tests

## Instalación Local

```bash
# Docker
docker run -d --name sonarqube -p 9000:9000 sonarqube:community

# Acceder en http://localhost:9000
# Usuario/password por defecto: admin/admin
```

## Configuración de Proyecto Python

### 1. sonar-project.properties

```properties
# Identificación
sonar.projectKey=mi-proyecto
sonar.projectName=Mi Proyecto Python
sonar.projectVersion=1.0.0

# Fuentes
sonar.sources=src
sonar.tests=tests
sonar.python.version=3.11

# Coverage
sonar.python.coverage.reportPaths=coverage.xml

# Exclusiones
sonar.exclusions=**/migrations/**,**/__pycache__/**,**/venv/**
```

### 2. Generar Reportes

```bash
# Ejecutar tests con coverage
pytest --cov=src --cov-report=xml

# Ejecutar análisis
sonar-scanner
```

### 3. GitHub Actions Integration

```yaml
# .github/workflows/sonar.yml
name: SonarQube Analysis

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  sonarqube:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: |
          pip install pytest pytest-cov
          pip install -r requirements.txt
      
      - name: Run tests with coverage
        run: pytest --cov=src --cov-report=xml
      
      - name: SonarQube Scan
        uses: sonarsource/sonarqube-scan-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
```

## Reglas Importantes

| ID | Severidad | Descripción |
|----|-----------|-------------|
| S5331 | Critical | Hardcoded secrets |
| S1192 | Major | String literals duplicados |
| S107 | Major | Demasiados parámetros (>7) |
| S3776 | Major | Complejidad cognitiva alta |
| S5754 | Major | Bare except clause |

## Quality Gates

Definir umbrales de calidad:

```
Condición                    | Umbral
-----------------------------|--------
Coverage                     | ≥ 80%
Duplicated Lines             | ≤ 3%
Maintainability Rating       | A
Reliability Rating           | A
Security Rating              | A
New Code Coverage            | ≥ 80%
```

---

## Recursos Adicionales

- [pytest Documentation](https://docs.pytest.org/)
- [Behave Documentation](https://behave.readthedocs.io/)
- [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/)
- [SonarQube Documentation](https://docs.sonarqube.org/)

---

*"La calidad no es un acto, es un hábito." - Aristóteles*
