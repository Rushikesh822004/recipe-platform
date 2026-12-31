# Online Recipe Platform

A Django web application for discovering, publishing, organizing, and reviewing cooking recipes. Users can create an account, browse recipes, filter them by category and cooking preferences, publish their own recipes, and share ratings and comments.

## Features

- User registration, login, and authenticated dashboard
- Create, view, edit, and delete recipes
- Recipe images, ingredients, and step-by-step instructions
- Cuisine, meal-type, and dietary categories
- Search by recipe title, description, and ingredients
- Filters for difficulty and cooking time
- 1–5 star ratings and written reviews
- Recipe information fields for preparation time, cooking time, servings, and nutrition

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | Python 3.11+, Django 5.2 |
| Frontend | HTML5, CSS3, Bootstrap 5, JavaScript |
| Database | SQLite |
| Image handling | Pillow |

Dependencies are declared in `pyproject.toml`.

## Project Structure

```text
recipe-platform/
├── recipe_platform/       # Django project settings and URL configuration
├── recipes/               # Recipe, category and review application
│   ├── models.py
│   ├── forms.py
│   ├── views.py
│   └── urls.py
├── static/                # CSS, JavaScript and static assets
├── media/                 # Uploaded recipe images
├── manage.py
├── pyproject.toml
└── uv.lock
```

## Run Locally

### 1. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install "django>=5.2.9" "pillow>=12.0.0"
```

### 3. Prepare the database and start Django

```bash
python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

## Notes

- The project uses SQLite for local development.
- Create your own account through the registration page. Do not rely on shared demo credentials.
- The checked-in settings are development-oriented: `DEBUG` is enabled, all hosts are allowed, and a development fallback secret key is configured. Before public deployment, set a unique `SESSION_SECRET`, set `DEBUG=False`, restrict `ALLOWED_HOSTS`, and configure production static-file and media storage.
