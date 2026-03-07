# Django Security 🔒

> Seguridad built-in de Django y mejores prácticas.

---

## Protecciones Built-in

| Protección | Activada por defecto |
|------------|---------------------|
| CSRF Protection | ✅ CsrfViewMiddleware |
| XSS Prevention | ✅ Template auto-escaping |
| SQL Injection | ✅ ORM parametrized |
| Clickjacking | ✅ X-Frame-Options |
| Session Security | ✅ Signed cookies |
| Password Hashing | ✅ PBKDF2/bcrypt |

---

## Settings de Seguridad

```python
# settings.py (producción)
DEBUG = False
ALLOWED_HOSTS = ['myapp.com', 'www.myapp.com']
SECRET_KEY = os.environ['SECRET_KEY']

# HTTPS
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_HSTS_SECONDS = 31536000

# Headers
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_BROWSER_XSS_FILTER = True
X_FRAME_OPTIONS = 'DENY'

# Passwords
AUTH_PASSWORD_VALIDATORS = [
    {'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
     'OPTIONS': {'min_length': 12}},
    {'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator'},
    {'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator'},
]
```

---

## CSRF

```python
# En templates
<form method="post">
    {% csrf_token %}
    ...
</form>

# En AJAX
headers: {'X-CSRFToken': getCookie('csrftoken')}

# Eximir vista (con cuidado)
from django.views.decorators.csrf import csrf_exempt

@csrf_exempt
def webhook(request):
    # Verificar firma del webhook en su lugar
    pass
```

---

## Check de Seguridad

```bash
python manage.py check --deploy
# Reporta configuraciones inseguras
```

---

## Conceptos Relacionados

- [[Django Middleware]] - Security middleware
- [[Django REST Framework]] - JWT auth
- [[OWASP Top 10]] - Vulnerabilidades comunes
- [[JWT Best Practices]] - JWT

---

*"Django's security is excellent by default. Don't disable it."*
