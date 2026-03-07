# Django Template Engine 🎨

> Sistema de templates de Django: tags, filters, herencia.

---

## Template Basics

```html
<!-- base.html -->
<!DOCTYPE html>
<html>
<head><title>{% block title %}My Site{% endblock %}</title></head>
<body>
    {% include 'partials/navbar.html' %}
    <main>{% block content %}{% endblock %}</main>
    {% include 'partials/footer.html' %}
</body>
</html>

<!-- page.html -->
{% extends 'base.html' %}
{% block title %}Products{% endblock %}
{% block content %}
    <h1>Products</h1>
    {% for product in products %}
        <div class="card">
            <h2>{{ product.name|title }}</h2>
            <p>{{ product.description|truncatewords:30 }}</p>
            <span>${{ product.price|floatformat:2 }}</span>
        </div>
    {% empty %}
        <p>No products available.</p>
    {% endfor %}
{% endblock %}
```

---

## Tags Útiles

```html
{% if user.is_authenticated %}
    Welcome, {{ user.username }}
{% elif user.is_anonymous %}
    <a href="{% url 'login' %}">Login</a>
{% endif %}

{% for item in items %}
    {{ forloop.counter }}. {{ item }}
    {% if forloop.last %}<hr>{% endif %}
{% endfor %}

{% with total=items|length %}
    Total items: {{ total }}
{% endwith %}

{% csrf_token %}
{% load static %}
<img src="{% static 'images/logo.png' %}">
```

---

## Custom Tags y Filters

```python
# myapp/templatetags/custom_tags.py
from django import template

register = template.Library()

@register.filter
def currency(value, symbol='$'):
    return f"{symbol}{value:,.2f}"

@register.simple_tag
def active_nav(request, url_name):
    if request.resolver_match.url_name == url_name:
        return 'active'
    return ''
```

```html
{% load custom_tags %}
{{ product.price|currency:"€" }}
<li class="{% active_nav request 'home' %}">Home</li>
```

---

## Conceptos Relacionados

- [[Django Forms and Validation]] - Forms en templates
- [[Django Security]] - XSS prevention
- [[Django Caching]] - Template caching

---

*"Django templates: simple, safe, and extensible."*
