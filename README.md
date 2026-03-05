# Django Learning - Basic to Advanced

A structured, hands-on guide to learning Python Django from scratch.

## Structure

This repo has two parts:

### 1. `chapters/` - Theory + Code Snippets
Each chapter has a `notes.md` (concepts) and example code files.

| # | Chapter | Topics |
|---|---------|--------|
| 01 | Introduction | What is Django, MVC vs MVT, why Django |
| 02 | Setup & First Project | Install, startproject, startapp, runserver |
| 03 | URLs & Views | URL routing, function views, HttpResponse |
| 04 | Templates | Template language, variables, loops, inheritance |
| 05 | Models & Databases | ORM, migrations, CRUD, relationships |
| 06 | Admin Panel | Register models, customize admin |
| 07 | Forms | Django forms, ModelForm, validation |
| 08 | Static Files & Media | CSS/JS, images, file uploads |
| 09 | Authentication | Login, logout, register, permissions |
| 10 | Class-Based Views | ListView, DetailView, CreateView, etc. |
| 11 | REST API with DRF | Django REST Framework, serializers, viewsets |
| 12 | Testing | Unit tests, test client, factory boy |
| 13 | Deployment | Gunicorn, Nginx, Docker, cloud deploy |
| 14 | Advanced Topics | Signals, middleware, caching, Celery, Channels |

### 2. `myproject/` - Growing Django Project
One project that evolves as you learn each chapter. Each commit adds new concepts.

## How to Use

1. Read the chapter notes
2. Try the code examples
3. Apply them in `myproject/`
4. Commit your progress

## Prerequisites

- Python 3.10+
- pip
- Basic Python knowledge (variables, functions, classes, loops)

## Quick Start

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install Django
pip install django

# Verify
python -m django --version
```
