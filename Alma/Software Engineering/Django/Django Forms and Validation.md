# Django Forms and Validation 📝

> Forms, validación y ModelForms en Django.

---

## Form Básico

```python
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
    priority = forms.ChoiceField(choices=[
        ('low', 'Low'), ('medium', 'Medium'), ('high', 'High')
    ])
    
    def clean_email(self):
        email = self.cleaned_data['email']
        if email.endswith('@spam.com'):
            raise forms.ValidationError("Spam emails not allowed")
        return email
    
    def clean(self):
        cleaned = super().clean()
        if cleaned.get('priority') == 'high' and not cleaned.get('message'):
            raise forms.ValidationError("High priority requires a message")
        return cleaned
```

---

## ModelForm

```python
class BookForm(forms.ModelForm):
    class Meta:
        model = Book
        fields = ['title', 'author', 'price', 'published']
        widgets = {
            'published': forms.DateInput(attrs={'type': 'date'}),
            'title': forms.TextInput(attrs={'class': 'form-control'}),
        }
    
    def clean_price(self):
        price = self.cleaned_data['price']
        if price <= 0:
            raise forms.ValidationError("Price must be positive")
        return price
```

---

## En Views

```python
def create_book(request):
    if request.method == 'POST':
        form = BookForm(request.POST)
        if form.is_valid():
            book = form.save()
            messages.success(request, 'Book created!')
            return redirect('book_detail', pk=book.pk)
    else:
        form = BookForm()
    return render(request, 'create_book.html', {'form': form})
```

---

## Conceptos Relacionados

- [[Django ORM Deep Dive]] - ModelForm
- [[Django REST Framework]] - Serializers (similar)
- [[Django Security]] - CSRF en forms

---

*"Validate early, validate often."*
