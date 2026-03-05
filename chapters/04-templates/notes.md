# Chapter 04: Templates

## Why Templates?

Writing HTML inside Python strings is messy. Templates let you write HTML in separate files with special tags for dynamic content.

```python
# BAD - HTML in Python
def home(request):
    return HttpResponse("<h1>Hello</h1><p>Tasks: 5</p>")

# GOOD - Using templates
def home(request):
    return render(request, 'tasks/home.html', {'task_count': 5})
```

## Setup Templates Directory

### Option 1: App-level templates (recommended for reusable apps)

```
tasks/
    templates/
        tasks/          # Namespace to avoid conflicts
            home.html
            list.html
```

### Option 2: Project-level templates

Create a `templates/` folder in your project root:

```
myproject/
    templates/
        base.html
    tasks/
    taskmanager/
```

Then in `settings.py`:

```python
TEMPLATES = [
    {
        'DIRS': [BASE_DIR / 'templates'],  # Add this
        ...
    },
]
```

## Using render()

```python
from django.shortcuts import render

def home(request):
    context = {
        'title': 'Task Manager',
        'tasks': ['Buy milk', 'Learn Django', 'Build app'],
        'count': 3,
    }
    return render(request, 'tasks/home.html', context)
```

## Django Template Language (DTL)

### Variables - `{{ }}`

```html
<h1>{{ title }}</h1>
<p>You have {{ count }} tasks.</p>
```

### Tags - `{% %}`

**If/Else:**
```html
{% if tasks %}
    <p>You have {{ tasks|length }} tasks.</p>
{% else %}
    <p>No tasks yet.</p>
{% endif %}
```

**For Loop:**
```html
<ul>
{% for task in tasks %}
    <li>{{ forloop.counter }}. {{ task }}</li>
{% empty %}
    <li>No tasks to show.</li>
{% endfor %}
</ul>
```

**Forloop variables:**

| Variable | Value |
|----------|-------|
| `forloop.counter` | Current iteration (1-indexed) |
| `forloop.counter0` | Current iteration (0-indexed) |
| `forloop.first` | True if first iteration |
| `forloop.last` | True if last iteration |

### Filters - `{{ variable|filter }}`

```html
{{ name|upper }}                  <!-- KAUSHAL -->
{{ name|lower }}                  <!-- kaushal -->
{{ name|title }}                  <!-- Kaushal -->
{{ text|truncatewords:10 }}       <!-- First 10 words... -->
{{ price|floatformat:2 }}         <!-- 999.00 -->
{{ date|date:"d M Y" }}           <!-- 06 Mar 2026 -->
{{ tasks|length }}                <!-- 3 -->
{{ description|default:"N/A" }}   <!-- Shows N/A if empty -->
{{ html_content|safe }}           <!-- Renders HTML (careful!) -->
```

### Comments

```html
{# This is a single-line comment #}

{% comment %}
    This is a
    multi-line comment
{% endcomment %}
```

## Template Inheritance (Most Important Concept)

Create a **base template** that all pages extend.

### base.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}Task Manager{% endblock %}</title>
    <style>
        body { font-family: Arial; margin: 0; padding: 0; }
        nav { background: #333; color: white; padding: 10px 20px; }
        nav a { color: white; margin-right: 15px; text-decoration: none; }
        .container { padding: 20px; max-width: 800px; margin: auto; }
        footer { background: #333; color: white; text-align: center; padding: 10px; margin-top: 50px; }
    </style>
    {% block extra_css %}{% endblock %}
</head>
<body>
    <nav>
        <a href="{% url 'tasks:list' %}">Tasks</a>
        <a href="{% url 'about' %}">About</a>
    </nav>

    <div class="container">
        {% block content %}
        {% endblock %}
    </div>

    <footer>
        <p>Task Manager &copy; 2026</p>
    </footer>

    {% block extra_js %}{% endblock %}
</body>
</html>
```

### home.html (extends base)

```html
{% extends 'base.html' %}

{% block title %}Home - Task Manager{% endblock %}

{% block content %}
<h1>Welcome to Task Manager</h1>
<p>You have {{ task_count }} tasks.</p>

<ul>
{% for task in tasks %}
    <li>
        <strong>{{ task.title }}</strong>
        {% if task.done %}
            <span style="color: green;">Done</span>
        {% else %}
            <span style="color: orange;">Pending</span>
        {% endif %}
    </li>
{% empty %}
    <li>No tasks yet. Create one!</li>
{% endfor %}
</ul>
{% endblock %}
```

## Include (Reusable Partials)

Break templates into smaller pieces:

```html
<!-- templates/tasks/_task_card.html -->
<div class="task-card">
    <h3>{{ task.title }}</h3>
    <p>Status: {{ task.status }}</p>
</div>
```

```html
<!-- templates/tasks/list.html -->
{% for task in tasks %}
    {% include 'tasks/_task_card.html' with task=task %}
{% endfor %}
```

## URL Tag

Never hardcode URLs. Use the `{% url %}` tag:

```html
<!-- Bad -->
<a href="/tasks/">All Tasks</a>

<!-- Good -->
<a href="{% url 'tasks:list' %}">All Tasks</a>

<!-- With arguments -->
<a href="{% url 'tasks:detail' task.id %}">{{ task.title }}</a>
```

## Practice Exercises

1. Create a `base.html` with nav, content block, and footer
2. Create `home.html` and `about.html` that extend `base.html`
3. Display a list of tasks using a for loop
4. Use template filters to format dates and text
5. Create a reusable `_task_card.html` partial

---

**Previous: [Chapter 03 - URLs & Views](../03-urls-and-views/notes.md)**
**Next: [Chapter 05 - Models & Databases](../05-models-and-databases/notes.md)**
