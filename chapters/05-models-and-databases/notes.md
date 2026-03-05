# Chapter 05: Models & Databases

## What is a Model?

A model is a Python class that represents a database table. Each attribute = a column.

```python
# This Python class...
class Task(models.Model):
    title = models.CharField(max_length=200)
    done = models.BooleanField(default=False)

# ...creates this SQL table:
# CREATE TABLE tasks_task (
#     id INTEGER PRIMARY KEY AUTOINCREMENT,
#     title VARCHAR(200) NOT NULL,
#     done BOOL NOT NULL DEFAULT 0
# );
```

> You write Python. Django writes the SQL. This is called **ORM** (Object-Relational Mapping).

## Defining Models

```python
# tasks/models.py
from django.db import models
from django.contrib.auth.models import User

class Task(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    done = models.BooleanField(default=False)
    priority = models.IntegerField(default=1)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    user = models.ForeignKey(User, on_delete=models.CASCADE)

    def __str__(self):
        return self.title

    class Meta:
        ordering = ['-created_at']
```

## Common Field Types

| Field | Python Type | Use For |
|-------|------------|---------|
| `CharField(max_length=N)` | str | Short text (name, title) |
| `TextField()` | str | Long text (description, body) |
| `IntegerField()` | int | Numbers |
| `FloatField()` | float | Decimal numbers |
| `DecimalField(max_digits, decimal_places)` | Decimal | Money/precise decimals |
| `BooleanField()` | bool | True/False |
| `DateField()` | date | Dates |
| `DateTimeField()` | datetime | Date + time |
| `EmailField()` | str | Email (with validation) |
| `URLField()` | str | URLs |
| `FileField(upload_to='')` | File | File uploads |
| `ImageField(upload_to='')` | Image | Image uploads |
| `SlugField()` | str | URL-friendly strings |

## Common Field Options

```python
title = models.CharField(
    max_length=200,        # Required for CharField
    blank=True,            # Can be empty in forms
    null=True,             # Can be NULL in database
    default='Untitled',    # Default value
    unique=True,           # No duplicates allowed
    db_index=True,         # Add database index (faster queries)
    choices=[              # Dropdown choices
        ('low', 'Low'),
        ('med', 'Medium'),
        ('high', 'High'),
    ],
)
```

> **Rule:** Use `blank=True` for forms, `null=True` for database. For string fields, prefer `blank=True` without `null=True` (use empty string instead of NULL).

## Migrations

Migrations are how Django applies model changes to the database.

```bash
# Step 1: Create migration files (after changing models.py)
python manage.py makemigrations

# Step 2: Apply migrations to database
python manage.py migrate

# See SQL that a migration will run
python manage.py sqlmigrate tasks 0001

# See migration status
python manage.py showmigrations
```

**Workflow:**
```
Change models.py → makemigrations → migrate
```

## CRUD Operations (Django ORM)

### Create

```python
# Method 1: create()
task = Task.objects.create(title='Buy milk', user=request.user)

# Method 2: save()
task = Task(title='Learn Django', user=request.user)
task.save()
```

### Read (Query)

```python
# Get all
tasks = Task.objects.all()

# Get one (raises DoesNotExist if not found)
task = Task.objects.get(id=1)

# Filter
pending = Task.objects.filter(done=False)
urgent = Task.objects.filter(priority__gte=3)  # priority >= 3

# Exclude
not_done = Task.objects.exclude(done=True)

# Order
tasks = Task.objects.order_by('-created_at')  # newest first

# Limit (slicing)
latest_5 = Task.objects.all()[:5]

# Count
total = Task.objects.count()
pending_count = Task.objects.filter(done=False).count()

# Check existence
exists = Task.objects.filter(title='Buy milk').exists()

# Get first/last
first = Task.objects.first()
last = Task.objects.last()
```

### Field Lookups (Filters)

```python
# Exact match
Task.objects.filter(title='Buy milk')

# Case-insensitive
Task.objects.filter(title__iexact='buy milk')

# Contains
Task.objects.filter(title__contains='milk')
Task.objects.filter(title__icontains='milk')  # case-insensitive

# Starts/ends with
Task.objects.filter(title__startswith='Buy')
Task.objects.filter(title__endswith='milk')

# In list
Task.objects.filter(priority__in=[1, 2, 3])

# Range
Task.objects.filter(priority__range=(1, 5))

# Comparison
Task.objects.filter(priority__gt=3)    # > 3
Task.objects.filter(priority__gte=3)   # >= 3
Task.objects.filter(priority__lt=3)    # < 3
Task.objects.filter(priority__lte=3)   # <= 3

# Date lookups
Task.objects.filter(created_at__year=2026)
Task.objects.filter(created_at__month=3)
Task.objects.filter(created_at__date=date.today())

# Null check
Task.objects.filter(description__isnull=True)
```

### Update

```python
# Single object
task = Task.objects.get(id=1)
task.title = 'Buy groceries'
task.save()

# Bulk update
Task.objects.filter(done=False).update(priority=1)
```

### Delete

```python
# Single
task = Task.objects.get(id=1)
task.delete()

# Bulk
Task.objects.filter(done=True).delete()
```

## Relationships

### One-to-Many (ForeignKey)

```python
class Category(models.Model):
    name = models.CharField(max_length=100)

class Task(models.Model):
    title = models.CharField(max_length=200)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
```

```python
# Forward: Task → Category
task.category.name

# Reverse: Category → Tasks
category.task_set.all()
```

### Many-to-Many

```python
class Tag(models.Model):
    name = models.CharField(max_length=50)

class Task(models.Model):
    title = models.CharField(max_length=200)
    tags = models.ManyToManyField(Tag)
```

```python
# Add/remove tags
task.tags.add(tag1, tag2)
task.tags.remove(tag1)
task.tags.clear()

# Query
task.tags.all()
tag.task_set.all()
```

### One-to-One

```python
class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    bio = models.TextField(blank=True)
```

### on_delete Options

| Option | What happens when parent is deleted |
|--------|--------------------------------------|
| `CASCADE` | Delete related objects too |
| `PROTECT` | Prevent deletion (raise error) |
| `SET_NULL` | Set to NULL (requires `null=True`) |
| `SET_DEFAULT` | Set to default value |
| `DO_NOTHING` | Do nothing (can break integrity) |

## Django Shell

Test your ORM queries interactively:

```bash
python manage.py shell
```

```python
>>> from tasks.models import Task
>>> Task.objects.create(title='Test task')
>>> Task.objects.all()
>>> Task.objects.filter(done=False).count()
```

## Practice Exercises

1. Create a `Task` model with: title, description, done, priority, created_at
2. Create a `Category` model and link it to Task with ForeignKey
3. Run migrations
4. Use the shell to create 5 tasks
5. Write queries: filter pending tasks, order by priority, count done tasks

---

**Previous: [Chapter 04 - Templates](../04-templates/notes.md)**
**Next: [Chapter 06 - Admin Panel](../06-admin-panel/notes.md)**
