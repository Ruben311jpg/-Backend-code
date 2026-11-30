# Words CRUD with Login

A small backend that stores words in a database, with user registration and login.
Each user can only see and change their own words.

## Architecture

| Layer | Technology |
|---|---|
| Language | Python |
| Web framework | Flask |
| Production server | Waitress (Windows) / Gunicorn (Linux) |
| Database | SQLite (`palabras.db`, created automatically) |
| Frontend | HTML + CSS + JavaScript (served by Flask at `/`) |

## Run it

```bash
pip install -r requirements.txt

# Development
python palabras.py                                  # http://127.0.0.1:5000/

# Production (Windows)
waitress-serve --listen=127.0.0.1:8000 palabras:app  # http://127.0.0.1:8000/

# Production (Linux / macOS)
gunicorn -w 4 -b 0.0.0.0:8000 palabras:app
```

In production, set a `SECRET_KEY` environment variable so session cookies can't be forged.

## API

### Authentication

| Method | Route | Body | Description |
|---|---|---|---|
| POST | `/register` | `{"username", "password"}` | Create an account and log in |
| POST | `/login` | `{"username", "password"}` | Log in |
| POST | `/logout` | — | Log out |
| GET | `/me` | — | Current user (401 if not logged in) |

### Words (login required)

| Method | Route | Body | SQL |
|---|---|---|---|
| POST | `/words` | `{"word"}` | `INSERT` |
| GET | `/words` | — | `SELECT` |
| PUT | `/words/<id>` | `{"word"}` | `UPDATE` |
| DELETE | `/words/<id>` | — | `DELETE` |

## Database

```sql
CREATE TABLE users (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    username      TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL
);

CREATE TABLE words (
    id      INTEGER PRIMARY KEY AUTOINCREMENT,
    word    TEXT NOT NULL,
    user_id INTEGER REFERENCES users(id)
);
```

## Security

- Passwords are stored **hashed** (`werkzeug.security`), never in plain text.
- Login state is kept in a **signed session cookie** (Flask `session`).
- All SQL uses **parameterised queries** (`?`) to prevent SQL injection.
- Every word query filters by `user_id`, so users can't read or edit other users' words.
