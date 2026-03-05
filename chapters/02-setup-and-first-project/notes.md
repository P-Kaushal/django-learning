# Chapter 02: Setup & First Project

## Step 1: Install Python

You should have Python 3.10+ installed. Verify:

```bash
python --version
# Python 3.10.x or higher
```

## Step 2: Create a Virtual Environment

A virtual environment keeps your project's packages separate from other projects.

```bash
# Create
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Mac/Linux)
source venv/bin/activate

# You'll see (venv) in your terminal prompt
```

> **Always work inside a virtual environment.** This is not optional.

## Step 3: Install Django

```bash
pip install django

# Verify
python -m django --version
# Should show 5.x or latest
```

## Step 4: Create Your First Project

```bash
django-admin startproject taskmanager .
```

The `.` at the end means "create in current directory" (no extra nesting).

You now have:

```
taskmanager/
    __init__.py
    settings.py      # Project configuration
    urls.py           # URL routing
    wsgi.py           # Deployment
    asgi.py           # Async deployment
manage.py             # CLI tool
```

## Step 5: Run the Development Server

```bash
python manage.py runserver
```

Open browser: `http://127.0.0.1:8000/`

You should see the Django welcome page with a rocket.

**To stop:** Press `Ctrl + C`

## Step 6: Create Your First App

A Django **project** contains multiple **apps**. Each app handles one feature.

```bash
python manage.py startapp tasks
```

This creates:

```
tasks/
    __init__.py
    admin.py        # Register models for admin panel
    apps.py         # App configuration
    models.py       # Database models
    tests.py        # Tests
    views.py        # Views (logic)
    migrations/     # Database migration files
        __init__.py
```

## Step 7: Register the App

Open `taskmanager/settings.py` and add your app to `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'tasks',  # Add this line
]
```

## Step 8: Your First View

Edit `tasks/views.py`:

```python
from django.http import HttpResponse

def home(request):
    return HttpResponse("Hello! Welcome to Task Manager.")
```

## Step 9: Create URL Routing

Create `tasks/urls.py` (new file):

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]
```

Now connect it to the main project. Edit `taskmanager/urls.py`:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('tasks.urls')),
]
```

## Step 10: Run and Test

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/` - you should see "Hello! Welcome to Task Manager."

## Understanding the Request Flow

```
Browser requests http://127.0.0.1:8000/

    1. Django checks taskmanager/urls.py
    2. Finds path('', include('tasks.urls'))
    3. Goes to tasks/urls.py
    4. Finds path('', views.home)
    5. Calls the home() function in views.py
    6. home() returns HttpResponse("Hello!...")
    7. Browser shows the text
```

## Important manage.py Commands

| Command | What it does |
|---------|-------------|
| `runserver` | Start development server |
| `startapp name` | Create a new app |
| `makemigrations` | Create migration files from model changes |
| `migrate` | Apply migrations to database |
| `createsuperuser` | Create admin account |
| `shell` | Open Django Python shell |
| `collectstatic` | Collect static files for deployment |
| `test` | Run tests |

## Common Mistakes

1. **Forgetting to add app to INSTALLED_APPS** - Your app won't work
2. **Not activating virtual environment** - You'll install packages globally
3. **Running commands outside project directory** - `manage.py` must be accessible
4. **Port already in use** - Another process is using port 8000. Use `python manage.py runserver 8001`

## Practice Exercise

1. Create a new view called `about` that returns "This is a task manager app built with Django."
2. Add a URL pattern `/about/` that points to this view
3. Test it in your browser

---

**Previous: [Chapter 01 - Introduction](../01-introduction/notes.md)**
**Next: [Chapter 03 - URLs & Views](../03-urls-and-views/notes.md)**
