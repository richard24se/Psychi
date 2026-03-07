# Django Testing 🧪

> Testing completo de aplicaciones Django.

---

## Test Client

```python
from django.test import TestCase, Client

class UserViewTest(TestCase):
    def setUp(self):
        self.client = Client()
        self.user = User.objects.create_user('test', 'test@example.com', 'pass123')
    
    def test_login(self):
        response = self.client.post('/login/', {'username': 'test', 'password': 'pass123'})
        self.assertEqual(response.status_code, 302)
    
    def test_profile_requires_auth(self):
        response = self.client.get('/profile/')
        self.assertEqual(response.status_code, 302)  # Redirect to login
    
    def test_profile_authenticated(self):
        self.client.login(username='test', password='pass123')
        response = self.client.get('/profile/')
        self.assertEqual(response.status_code, 200)
```

---

## Model Tests

```python
class BookModelTest(TestCase):
    def test_create_book(self):
        author = Author.objects.create(name="Test Author")
        book = Book.objects.create(title="Test Book", author=author, price=29.99)
        self.assertEqual(str(book), "Test Book")
        self.assertEqual(book.author.name, "Test Author")
    
    def test_book_price_validation(self):
        with self.assertRaises(ValidationError):
            book = Book(title="Free", price=-10)
            book.full_clean()
```

---

## DRF API Tests

```python
from rest_framework.test import APITestCase
from rest_framework import status

class UserAPITest(APITestCase):
    def setUp(self):
        self.user = User.objects.create_user('admin', password='admin123')
        self.client.force_authenticate(user=self.user)
    
    def test_list_users(self):
        response = self.client.get('/api/users/')
        self.assertEqual(response.status_code, status.HTTP_200_OK)
    
    def test_create_user(self):
        data = {'username': 'new_user', 'email': 'new@example.com'}
        response = self.client.post('/api/users/', data)
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
```

---

## Fixtures y Factory

```python
# Con factory_boy
import factory

class UserFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = User
    username = factory.Sequence(lambda n: f'user{n}')
    email = factory.LazyAttribute(lambda o: f'{o.username}@example.com')

class BookFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = Book
    title = factory.Faker('sentence')
    author = factory.SubFactory(AuthorFactory)
    price = factory.Faker('pydecimal', min_value=5, max_value=100)
```

---

## Conceptos Relacionados

- [[Django ORM Deep Dive]] - ORM
- [[Django REST Framework]] - DRF
- [[Django Celery Integration]] - Async testing

---

*"Test your Django apps like your career depends on it."*
