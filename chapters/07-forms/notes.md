# Chapter 07: Forms

## Why Django Forms?

Forms handle:
- Rendering HTML form fields
- Validating user input
- Displaying error messages
- Saving data to database

## Two Types of Forms

### 1. Regular Form (forms.Form)

For forms NOT tied to a model:

```python
# tasks/forms.py
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
```

### 2. Model Form (forms.ModelForm)

For forms tied to a model (most common):

```python
# tasks/forms.py
from django import forms
from .models import Task

class TaskForm(forms.ModelForm):
    class Meta:
        model = Task
        fields = ['title', 'description', 'category', 'priority']
        # Or: fields = '__all__'
        # Or: exclude = ['user', 'created_at']

        widgets = {
            'title': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'Enter task title'
            }),
            'description': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 4
            }),
        }
```

## Using Forms in Views

### Display + Process Pattern

```python
# tasks/views.py
from django.shortcuts import render, redirect
from .forms import TaskForm

def task_create(request):
    if request.method == 'POST':
        form = TaskForm(request.POST)
        if form.is_valid():
            task = form.save(commit=False)
            task.user = request.user
            task.save()
            return redirect('tasks:list')
    else:
        form = TaskForm()

    return render(request, 'tasks/task_form.html', {'form': form})
```

### Edit Existing Object

```python
def task_edit(request, pk):
    task = get_object_or_404(Task, pk=pk)

    if request.method == 'POST':
        form = TaskForm(request.POST, instance=task)
        if form.is_valid():
            form.save()
            return redirect('tasks:detail', pk=pk)
    else:
        form = TaskForm(instance=task)

    return render(request, 'tasks/task_form.html', {'form': form})
```

## Rendering Forms in Templates

```html
<!-- Method 1: Auto-render all fields -->
<form method="POST">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
</form>

<!-- Method 2: Manual rendering (more control) -->
<form method="POST">
    {% csrf_token %}

    <div>
        <label for="{{ form.title.id_for_label }}">Title:</label>
        {{ form.title }}
        {% if form.title.errors %}
            <span class="error">{{ form.title.errors.0 }}</span>
        {% endif %}
    </div>

    <div>
        <label>Description:</label>
        {{ form.description }}
    </div>

    <button type="submit">Save</button>
</form>
```

> **Never forget `{% csrf_token %}`** - it protects against Cross-Site Request Forgery attacks.

## Form Validation

### Built-in Validation

```python
class TaskForm(forms.ModelForm):
    class Meta:
        model = Task
        fields = ['title', 'description', 'priority']

    # Validate a single field
    def clean_title(self):
        title = self.cleaned_data['title']
        if len(title) < 3:
            raise forms.ValidationError("Title must be at least 3 characters.")
        return title

    # Validate multiple fields together
    def clean(self):
        cleaned_data = super().clean()
        title = cleaned_data.get('title')
        description = cleaned_data.get('description')
        if title and description and title == description:
            raise forms.ValidationError("Title and description can't be the same.")
        return cleaned_data
```

## Common Form Fields

| Field | HTML Element |
|-------|-------------|
| `CharField` | `<input type="text">` |
| `EmailField` | `<input type="email">` |
| `IntegerField` | `<input type="number">` |
| `BooleanField` | `<input type="checkbox">` |
| `ChoiceField` | `<select>` |
| `DateField` | `<input type="date">` |
| `FileField` | `<input type="file">` |

## Practice Exercises

1. Create a `TaskForm` using ModelForm
2. Build a view that handles both GET (show form) and POST (save data)
3. Add custom validation (title min length, priority range)
4. Render the form manually with error messages
5. Create an edit view that pre-fills the form

---

**Previous: [Chapter 06 - Admin Panel](../06-admin-panel/notes.md)**
**Next: [Chapter 08 - Static Files & Media](../08-static-files-and-media/notes.md)**
