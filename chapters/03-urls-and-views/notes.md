# Chapter 03: URLs and Views

## How URLs Work in Django

Django uses a **URL dispatcher** - it matches the URL the user visits to a Python function (view).

```
URL Pattern          →    View Function    →    Response
/                    →    home()           →    "Welcome!"
/about/              →    about()          →    "About page"
/tasks/              →    task_list()      →    List of tasks
/tasks/5/            →    task_detail(5)   →    Task #5 details
```

## URL Patterns

### Basic URLs

```python
# tasks/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('about/', views.about, name='about'),
    path('contact/', views.contact, name='contact'),
]
```

### Dynamic URLs (Capturing Values)

```python
urlpatterns = [
    # Captures an integer
    path('task/<int:task_id>/', views.task_detail, name='task_detail'),

    # Captures a string
    path('category/<str:name>/', views.category, name='category'),

    # Captures a slug (letters, numbers, hyphens)
    path('post/<slug:post_slug>/', views.post, name='post'),
]
```

**Path converters:**

| Converter | Matches | Example |
|-----------|---------|---------|
| `str` | Any non-empty string (default) | `hello`, `my-page` |
| `int` | Any positive integer | `1`, `42`, `100` |
| `slug` | Letters, numbers, hyphens, underscores | `my-first-post` |
| `uuid` | UUID format | `075194d3-6885-...` |
| `path` | Any string including `/` | `docs/chapter1/intro` |

## Views in Detail

### Function-Based Views (FBV)

Every view:
1. Takes a `request` object as first argument
2. Returns an `HttpResponse` object

```python
# tasks/views.py
from django.http import HttpResponse

def home(request):
    return HttpResponse("<h1>Home Page</h1>")

def about(request):
    return HttpResponse("<h1>About</h1><p>Task Manager App</p>")

def task_detail(request, task_id):
    return HttpResponse(f"<h1>Task #{task_id}</h1>")
```

### The Request Object

The `request` object contains everything about the incoming request:

```python
def debug_view(request):
    info = f"""
    Method: {request.method}
    Path: {request.path}
    User: {request.user}
    GET params: {request.GET}
    POST data: {request.POST}
    """
    return HttpResponse(f"<pre>{info}</pre>")
```

### Returning Different Response Types

```python
from django.http import HttpResponse, JsonResponse, HttpResponseRedirect

# Plain text
def text_view(request):
    return HttpResponse("Hello", content_type="text/plain")

# JSON
def api_view(request):
    data = {'tasks': ['Buy milk', 'Code'], 'count': 2}
    return JsonResponse(data)

# Redirect
def old_page(request):
    return HttpResponseRedirect('/new-page/')
```

### HTTP Status Codes

```python
# 404 Not Found
from django.http import Http404

def task_detail(request, task_id):
    if task_id > 100:
        raise Http404("Task does not exist")
    return HttpResponse(f"Task {task_id}")

# Other status codes
def custom_status(request):
    return HttpResponse("Created!", status=201)
```

## URL Namespacing

When you have multiple apps, URL names might conflict. Use namespaces:

```python
# tasks/urls.py
app_name = 'tasks'  # This sets the namespace

urlpatterns = [
    path('', views.task_list, name='list'),
    path('<int:pk>/', views.task_detail, name='detail'),
]
```

Now reference URLs as `tasks:list` and `tasks:detail`.

## The `reverse()` Function

Build URLs programmatically instead of hardcoding:

```python
from django.urls import reverse

# In a view
def redirect_example(request):
    url = reverse('tasks:detail', args=[5])
    # url = '/tasks/5/'
    return HttpResponseRedirect(url)
```

## URL Include Pattern

Keep URLs organized by app:

```python
# taskmanager/urls.py (main project)
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('tasks.urls')),           # tasks app URLs
    path('accounts/', include('users.urls')),   # users app URLs
]
```

## Practical Example

```python
# tasks/views.py
from django.http import HttpResponse, JsonResponse

TASKS = [
    {'id': 1, 'title': 'Buy groceries', 'done': False},
    {'id': 2, 'title': 'Learn Django', 'done': False},
    {'id': 3, 'title': 'Build a project', 'done': False},
]

def task_list(request):
    html = "<h1>My Tasks</h1><ul>"
    for task in TASKS:
        status = "Done" if task['done'] else "Pending"
        html += f"<li>{task['title']} - {status}</li>"
    html += "</ul>"
    return HttpResponse(html)

def task_detail(request, task_id):
    for task in TASKS:
        if task['id'] == task_id:
            return JsonResponse(task)
    return HttpResponse("Task not found", status=404)

def task_list_api(request):
    return JsonResponse({'tasks': TASKS})
```

```python
# tasks/urls.py
from django.urls import path
from . import views

app_name = 'tasks'

urlpatterns = [
    path('', views.task_list, name='list'),
    path('<int:task_id>/', views.task_detail, name='detail'),
    path('api/', views.task_list_api, name='api'),
]
```

## Practice Exercises

1. Create views for: home, about, contact pages
2. Create a dynamic URL `/greet/<str:name>/` that shows "Hello, {name}!"
3. Create an API endpoint that returns tasks as JSON
4. Use `reverse()` to redirect from `/` to `/tasks/`

---

**Previous: [Chapter 02 - Setup & First Project](../02-setup-and-first-project/notes.md)**
**Next: [Chapter 04 - Templates](../04-templates/notes.md)**
