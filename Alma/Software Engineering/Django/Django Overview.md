# Django Overview 🎸

> Framework web full-stack de Python.

---

## Setup

```bash
pip install django
django-admin startproject myproject
cd myproject
python manage.py startapp api
python manage.py runserver
```

---

## Models

```python
# models.py
from django.db import models


class User(models.Model):
    email = models.EmailField(unique=True)
    name = models.CharField(max_length=100)
    created_at = models.DateTimeField(auto_now_add=True)
    is_active = models.BooleanField(default=True)
    
    class Meta:
        ordering = ['-created_at']
    
    def __str__(self):
        return self.email


class Post(models.Model):
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    content = models.TextField()
    published = models.BooleanField(default=False)
```

---

## Views

```python
# views.py
from django.views.generic import ListView, DetailView
from django.http import JsonResponse
from .models import Post


class PostListView(ListView):
    model = Post
    template_name = 'posts/list.html'
    context_object_name = 'posts'
    paginate_by = 10


def api_posts(request):
    posts = Post.objects.filter(published=True).values('id', 'title')
    return JsonResponse(list(posts), safe=False)
```

---

## URLs

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('posts/', views.PostListView.as_view(), name='post-list'),
    path('api/posts/', views.api_posts, name='api-posts'),
]
```

---

## Conceptos Relacionados

- [[Django REST Framework]] - API REST
- [[Django ORM]] - Base de datos
- [[FastAPI Zero to Hero]] - Alternativa moderna
- [[Software Engineering]] - Índice

---

*"The web framework for perfectionists with deadlines."*
