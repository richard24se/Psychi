# Django Admin Customization 🎛️

> Personalizar el admin de Django para productividad máxima.

---

## ModelAdmin Básico

```python
from django.contrib import admin

@admin.register(Book)
class BookAdmin(admin.ModelAdmin):
    list_display = ['title', 'author', 'price', 'published', 'is_expensive']
    list_filter = ['published', 'author']
    search_fields = ['title', 'author__name']
    date_hierarchy = 'published'
    ordering = ['-published']
    list_per_page = 25
    readonly_fields = ['created_at']
    
    fieldsets = (
        (None, {'fields': ('title', 'author')}),
        ('Details', {'fields': ('price', 'published'), 'classes': ('collapse',)}),
    )
    
    @admin.display(boolean=True, description='Expensive?')
    def is_expensive(self, obj):
        return obj.price > 50
```

---

## Inlines

```python
class OrderItemInline(admin.TabularInline):
    model = OrderItem
    extra = 1
    readonly_fields = ['subtotal']

@admin.register(Order)
class OrderAdmin(admin.ModelAdmin):
    inlines = [OrderItemInline]
    list_display = ['id', 'customer', 'total', 'status', 'created_at']
```

---

## Custom Actions

```python
@admin.register(Order)
class OrderAdmin(admin.ModelAdmin):
    actions = ['mark_as_shipped', 'export_csv']
    
    @admin.action(description='Mark as shipped')
    def mark_as_shipped(self, request, queryset):
        updated = queryset.update(status='shipped')
        self.message_user(request, f'{updated} orders marked as shipped.')
    
    @admin.action(description='Export to CSV')
    def export_csv(self, request, queryset):
        response = HttpResponse(content_type='text/csv')
        response['Content-Disposition'] = 'attachment; filename="orders.csv"'
        writer = csv.writer(response)
        writer.writerow(['ID', 'Customer', 'Total', 'Status'])
        for order in queryset:
            writer.writerow([order.id, order.customer, order.total, order.status])
        return response
```

---

## Conceptos Relacionados

- [[Django ORM Deep Dive]] - ORM
- [[Django Security]] - Seguridad admin
- [[Django REST Framework]] - API alternativa

---

*"Django admin: the best feature you get for free."*
