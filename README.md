# Cadastria

A Django web application with full CRUD (create, read, update, delete) for a book catalogue — list, detail, create, edit and delete views backed by Django forms, templates and SQLite.

> Honest scope note: the repository description mentions cadastral/GIS mapping, but the code currently in this repo implements the book-catalogue CRUD app described above (see `project/app/`). GIS features are not present in the committed code.

## Features (from the code)

- `Book` model: title, author, genre, publication year
- List / detail / create / edit / delete views (`project/app/views.py`)
- `BookForm` ModelForm with Bootstrap-style `form-control` widgets
- URL routes: `/`, `/book/<id>/`, `/book/new/`, `/book/<id>/edit/`, `/book/<id>/delete/`, plus Django admin at `/admin/`
- SQLite database (`django.db.backends.sqlite3` in settings) — no PostgreSQL/PostGIS is configured

## Tech stack

- Python · Django 5.0 (settings generated with Django 5.0.4)
- SQLite · Django templates · HTML/CSS

## Project structure

```text
project/
├── manage.py
├── project/        # settings, root URLs, WSGI/ASGI
└── app/            # models, views, forms, urls, templates, static, migrations
```

```mermaid
flowchart LR
    B[Browser] --> V[Django views + forms]
    V --> M[Book model]
    M --> DB[(SQLite)]
    V --> T[Templates]
```

## Setup

```bash
cd project
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r ../requirements.txt
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000/ .

## Limitations / notes

- Development settings: `DEBUG = True`, empty `ALLOWED_HOSTS`, and a hardcoded `SECRET_KEY` in `settings.py` — change all three (secret via environment variable) before any deployment, and treat the committed key as compromised.
- A `db.sqlite3` file and `__pycache__` directories are committed in history; `.gitignore` now covers them, but untracking them is a separate cleanup step.
- No authentication/authorization on CRUD views; no tests beyond the Django stub.
