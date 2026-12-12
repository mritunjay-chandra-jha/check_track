# check_track — Spendly

**Spendly** is a personal expense tracker web app built with Flask. Log your expenses, understand your spending patterns, and filter by time period.

> **Status:** Early development. The landing, login, and register pages are in place; authentication, the database layer, and expense management are still being built.

## Tech stack

- **Backend:** Python, Flask 3.1
- **Templates:** Jinja2
- **Frontend:** HTML, CSS, vanilla JavaScript
- **Database:** SQLite (planned)
- **Testing:** pytest, pytest-flask

## Project structure

```
expense-tracker/expense-tracker/
├── app.py               # Flask app and routes
├── requirements.txt     # Python dependencies
├── database/
│   ├── __init__.py
│   └── db.py            # SQLite helpers: get_db(), init_db(), seed_db() (to be written)
├── templates/
│   ├── base.html        # Shared layout (nav + footer)
│   ├── landing.html     # Home / marketing page
│   ├── login.html       # Sign-in form
│   └── register.html    # Sign-up form
└── static/
    ├── css/style.css    # App styles
    └── js/main.js       # Client-side scripts (to be added)
```

## Getting started

Requires Python 3.9+.

```bash
cd expense-tracker/expense-tracker
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Then open <http://localhost:5001>.

## Routes

| Route                     | Description      | Status         |
|---------------------------|------------------|----------------|
| `/`                       | Landing page     | ✅ Done        |
| `/register`               | Create account   | 🟡 UI only     |
| `/login`                  | Sign in          | 🟡 UI only     |
| `/logout`                 | Sign out         | ⏳ Planned     |
| `/profile`                | User profile     | ⏳ Planned     |
| `/expenses/add`           | Add an expense   | ⏳ Planned     |
| `/expenses/<id>/edit`     | Edit an expense  | ⏳ Planned     |
| `/expenses/<id>/delete`   | Delete an expense| ⏳ Planned     |

## Roadmap

1. Database setup (`database/db.py`)
2. User registration
3. Login / logout
4. Profile page
5. Dashboard with spending insights
6. Filter expenses by time period
7. Add expense
8. Edit expense
9. Delete expense

## Running tests

```bash
cd expense-tracker/expense-tracker
pytest
```
