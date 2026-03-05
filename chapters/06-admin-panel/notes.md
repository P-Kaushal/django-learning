# Chapter 06: Admin Panel

## What is Django Admin?

Django comes with a built-in admin panel that lets you manage your database through a web UI. No extra code needed.

## Setup

### 1. Run Migrations (if not done)

```bash
python manage.py migrate
```

### 2. Create a Superuser

```bash
python manage.py createsuperuser
# Enter: username, email, password
```

### 3. Access Admin

Run the server and visit: `http://127.0.0.1:8000/admin/`

## Register Models

```python
# tasks/admin.py
from django.contrib import admin
from .models import Task, Category

admin.site.register(Task)
admin.site.register(Category)
```

Now you can add, edit, and delete Tasks and Categories from the admin panel.

## Customize Admin Display

```python
# tasks/admin.py
from django.contrib import admin
from .models import Task, Category

@admin.register(Task)
class TaskAdmin(admin.ModelAdmin):
    # Columns shown in list view
    list_display = ['title', 'category', 'done', 'priority', 'created_at']

    # Filters in sidebar
    list_filter = ['done', 'priority', 'category']

    # Search bar
    search_fields = ['title', 'description']

    # Editable directly in list view
    list_editable = ['done', 'priority']

    # Fields shown when editing
    fields = ['title', 'description', 'category', 'done', 'priority']

    # Read-only fields
    readonly_fields = ['created_at', 'updated_at']

    # Order
    ordering = ['-created_at']

    # Number of items per page
    list_per_page = 25

    # Date hierarchy navigation
    date_hierarchy = 'created_at'

    # Prepopulate slug from title
    # prepopulated_fields = {'slug': ('title',)}


@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
    list_display = ['name']
    search_fields = ['name']
```

## Admin Actions

Add custom bulk actions:

```python
@admin.register(Task)
class TaskAdmin(admin.ModelAdmin):
    list_display = ['title', 'done', 'priority']
    actions = ['mark_done', 'mark_undone']

    @admin.action(description='Mark selected tasks as done')
    def mark_done(self, request, queryset):
        queryset.update(done=True)

    @admin.action(description='Mark selected tasks as not done')
    def mark_undone(self, request, queryset):
        queryset.update(done=False)
```

## Inline Models

Edit related models in the same page:

```python
class TaskInline(admin.TabularInline):  # or StackedInline
    model = Task
    extra = 1  # Number of empty forms to show

@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
    list_display = ['name']
    inlines = [TaskInline]
```

## Customize Admin Site

```python
# taskmanager/urls.py or admin.py
admin.site.site_header = "Task Manager Admin"
admin.site.site_title = "Task Manager"
admin.site.index_title = "Dashboard"
```

## Practice Exercises

1. Register your models in admin
2. Customize list_display, list_filter, and search_fields
3. Add a custom admin action to change task priority
4. Use inline to edit tasks from the category page

---

**Previous: [Chapter 05 - Models & Databases](../05-models-and-databases/notes.md)**
**Next: [Chapter 07 - Forms](../07-forms/notes.md)**
