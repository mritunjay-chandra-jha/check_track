# Spendly — project context

Spendly is a personal expense tracker web app (amounts in rupees, ₹). Users register, log in, record expenses, and see spending by category and time period. It is a step-by-step learning project: features are built in order, one step per session.

## Stack

- Python + Flask 3.1 (Werkzeug for password hashing)
- SQLite via the built-in `sqlite3` module (no ORM)
- Jinja2 templates, plain CSS and vanilla JavaScript (no frameworks)
- pytest + pytest-flask for tests

## Layout

The app lives in `expense-tracker/expense-tracker/` (note the double folder).

```
app.py               # Flask app and routes (port 5001, debug on)
requirements.txt
database/db.py       # get_db(), init_db(), seed_db()  (Step 1, not yet written)
templates/           # base.html, landing.html, login.html, register.html
static/css/style.css # finished styles
static/js/main.js    # empty
```

## Run locally (Windows)

```
cd expense-tracker\expense-tracker
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open http://localhost:5001. `venv/`, `*.db`, `.env` are git-ignored.

## Conventions

- All database access goes through `get_db()` in `database/db.py`; use parameterized queries (`?`), never string formatting.
- Hash passwords with `werkzeug.security` (`generate_password_hash` / `check_password_hash`). Never store plain text.
- Use `row_factory = sqlite3.Row` and enable `PRAGMA foreign_keys = ON`.
- Keep templates extending `base.html`; reuse existing CSS classes in `style.css` before adding new ones.
- Keep it simple: no new dependencies unless a step needs one.

## Planned schema

- `users`: id, name, email (unique), password_hash, created_at
- `expenses`: id, user_id (FK to users), amount, category, date, description, created_at

## Step checklist

Steps 2, 5 and 6 are inferred (the code only names 1, 3, 4, 7, 8, 9). Update this list as steps are finished.

- [x] Landing, login and register pages (design only)
- [ ] Step 1: Database setup (`database/db.py`, create tables on app start, seed sample data)
- [ ] Step 2: Register and login (routes accept POST, hashed passwords, sessions; fixes current 405 on form submit)
- [ ] Step 3: Logout (`/logout`)
- [ ] Step 4: Profile page (`/profile`)
- [ ] Step 5: Dashboard with spending totals per category
- [ ] Step 6: Filter by time period (last week, last month, custom range)
- [ ] Step 7: Add expense (`/expenses/add`)
- [ ] Step 8: Edit expense (`/expenses/<id>/edit`)
- [ ] Step 9: Delete expense (`/expenses/<id>/delete`)

Steps 2–9 depend on Step 1. The dashboard (Step 5) is most useful after Step 7.

## Workflow

- One branch per step (e.g. `step-1-database`); merge into `main` when it works.
- Commit and push before ending a session; a new session only sees what is in the repo.
- Placeholder routes in `app.py` return "coming in Step N" text; replace them as each step is built.
