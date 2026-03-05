# Chapter 01: Introduction to Django

## What is Django?

Django is a **high-level Python web framework** that makes it easy to build web applications quickly. It was created in 2005 and is used by companies like Instagram, Pinterest, and Mozilla.

**Think of it like this:** If building a website is like building a house, Django gives you pre-made walls, doors, and plumbing. You just assemble them.

## Why Django?

| Feature | What it means |
|---------|---------------|
| **Batteries included** | Comes with admin panel, auth, ORM, forms built-in |
| **Fast development** | Write less code, build faster |
| **Secure** | Handles SQL injection, XSS, CSRF out of the box |
| **Scalable** | Instagram runs on Django |
| **Great docs** | One of the best documented frameworks |
| **Large community** | Easy to find help and packages |

## Web Framework Basics

When you type a URL in your browser:

```
1. Browser sends a REQUEST to the server
2. Server processes it (runs your code)
3. Server sends back a RESPONSE (HTML page)
```

A **web framework** handles all the boring parts (parsing requests, routing URLs, connecting to databases) so you can focus on YOUR logic.

## MVC vs MVT

Most web frameworks use **MVC** (Model-View-Controller):
- **Model** = Database/data
- **View** = What the user sees (HTML)
- **Controller** = Logic that connects model and view

Django uses **MVT** (Model-View-Template):
- **Model** = Database/data (same as MVC)
- **View** = Logic/controller (processes request, returns response)
- **Template** = What the user sees (HTML)

```
MVC                    Django (MVT)
---------              -----------
Model       =          Model
View        =          Template
Controller  =          View
```

> The naming is confusing at first. Just remember: **Django's "View" is the brain, "Template" is the face.**

## Django Project Structure

When you create a Django project, you get:

```
myproject/
    manage.py           # Command-line tool (runserver, migrate, etc.)
    myproject/
        __init__.py     # Makes this a Python package
        settings.py     # All project settings
        urls.py         # URL routing (which URL goes where)
        wsgi.py         # For deployment (Web Server Gateway Interface)
        asgi.py         # For async deployment
```

## Key Terms

| Term | Meaning |
|------|---------|
| **Project** | The entire web application |
| **App** | A module inside the project (e.g., blog, users, shop) |
| **View** | A Python function that takes a request and returns a response |
| **Template** | An HTML file with special Django tags |
| **Model** | A Python class that maps to a database table |
| **Migration** | Auto-generated SQL to create/modify database tables |
| **URL conf** | Mapping of URLs to views |
| **ORM** | Object-Relational Mapping - talk to database using Python, not SQL |

## Django vs Other Frameworks

| | Django | Flask | FastAPI |
|---|--------|-------|---------|
| Type | Full-stack | Micro | API-focused |
| Admin panel | Built-in | No | No |
| ORM | Built-in | No (use SQLAlchemy) | No |
| Learning curve | Medium | Easy | Easy |
| Best for | Full websites | Small apps, APIs | Fast APIs |

## What We'll Build

Throughout this course, we'll build a **Task Manager** application that grows with each chapter:
- Chapter 2-3: Basic pages
- Chapter 4: Nice templates
- Chapter 5-6: Database + admin
- Chapter 7: Task creation forms
- Chapter 8: Styled with CSS
- Chapter 9: User accounts
- Chapter 10: Better code structure
- Chapter 11: REST API
- Chapter 12: Tests
- Chapter 13: Deploy it

---

**Next: [Chapter 02 - Setup & First Project](../02-setup-and-first-project/notes.md)**
