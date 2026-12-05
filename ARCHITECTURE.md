# Student Manager: Architecture

A small full-stack web app. Teachers create an account, then add and manage their
students' marks. The app calculates grades, ranking and class statistics.

| Layer | Technology | Hosted on (free tier) |
|---|---|---|
| Frontend | React 19, TypeScript, Vite | Vercel |
| Backend | Python, Flask 3, Gunicorn | Render |
| Database | PostgreSQL (via psycopg 3) | Neon |

---

## 1. Big picture

```mermaid
flowchart LR
    B["Browser<br/>(teacher)"]
    subgraph Vercel
        FE["React app<br/>(static files)"]
        P["/api/* proxy<br/>(vercel.json rewrite)"]
    end
    subgraph Render
        API["Flask API<br/>(Gunicorn)"]
    end
    subgraph Neon
        DB[("PostgreSQL<br/>users · students")]
    end

    B -- "loads HTML/JS/CSS" --> FE
    B -- "fetch('/api/...')<br/>+ session cookie" --> P
    P -- "HTTPS" --> API
    API -- "SQL over TLS<br/>(DATABASE_URL)" --> DB
```

**How the pieces connect**

1. The browser downloads the React app from Vercel.
2. React calls the API with relative URLs such as `/api/students`.
3. Vercel's rewrite rule in `frontend/vercel.json` forwards every `/api/*` request to
   the Flask app on Render. To the browser, frontend and API share **one domain**,
   so the login cookie is first-party and browsers don't block it.
4. Flask reads the session cookie to identify the teacher, then queries Neon
   PostgreSQL using the `DATABASE_URL` environment variable.
5. Flask returns JSON, and React updates the screen.

In local development, the Vite dev server does the same job as the Vercel proxy
(`frontend/vite.config.ts` forwards `/api` to `http://127.0.0.1:5000`).

---

## 2. Database

### 2.1 Tables

The schema is created by `backend/database.py → initialize_database()`
(run once with `py -m backend.init_db`; safe to re-run).

**`users`**: one row per teacher account

| Column | Type | Rules |
|---|---|---|
| `id` | `BIGSERIAL` | **Primary key**, auto-increment |
| `email` | `TEXT` | `NOT NULL`, **`UNIQUE`** (stored lowercase) |
| `password_hash` | `TEXT` | `NOT NULL`, a Werkzeug hash, never the plain password |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, defaults to now |

**`students`**: one row per student, owned by one teacher

| Column | Type | Rules |
|---|---|---|
| `user_id` | `BIGINT` | **Foreign key → `users.id`**, `ON DELETE CASCADE` |
| `name` | `TEXT` | `NOT NULL` |
| `marks` | `SMALLINT` | `NOT NULL`, `CHECK (marks BETWEEN 0 AND 100)` |

Unique index `students_owner_name_unique` on `(user_id, name)`: a name can appear
only once per teacher, but two teachers can each have a student called "Ali".

**`app_migrations`**: bookkeeping, records which one-time schema upgrades already ran

| Column | Type | Rules |
|---|---|---|
| `name` | `TEXT` | **Primary key** |
| `applied_at` | `TIMESTAMPTZ` | defaults to now |

### 2.2 Relationship diagram

```mermaid
erDiagram
    USERS ||--o{ STUDENTS : "owns"
    USERS {
        bigint id PK
        text email UK
        text password_hash
        timestamptz created_at
    }
    STUDENTS {
        bigint user_id FK "→ users.id"
        text name "unique per user_id"
        smallint marks "0–100"
    }
    APP_MIGRATIONS {
        text name PK
        timestamptz applied_at
    }
```

- **One-to-many:** one teacher (`users`) has zero or many `students`.
- The link is `students.user_id = users.id`.
- **`ON DELETE CASCADE`:** if a teacher's account is deleted, their students are
  deleted automatically.
- `app_migrations` stands alone (no relationship).

The SQL that creates them:

```sql
CREATE TABLE users (
    id            BIGSERIAL PRIMARY KEY,
    email         TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE students (
    name    TEXT NOT NULL,
    marks   SMALLINT NOT NULL CHECK (marks BETWEEN 0 AND 100),
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE
);

CREATE UNIQUE INDEX students_owner_name_unique
    ON students (COALESCE(user_id, 0), name);
```

### 2.3 How the tables are "joined"

The app never needs a SQL `JOIN` at runtime. After login, the teacher's `users.id`
is stored in the session cookie. Every student query then **filters by that id**,
which enforces the relationship and keeps each teacher's data private:

```sql
-- list my students
SELECT name, marks FROM students WHERE user_id = %s ORDER BY name;

-- change one of my students' marks
UPDATE students SET marks = %s WHERE user_id = %s AND name = %s;
```

If you wanted to query both tables together (for example, an admin report), the
join would look like this. It is shown for explanation only; the app doesn't run it:

```sql
SELECT u.email, COUNT(s.name) AS students, ROUND(AVG(s.marks), 1) AS average
FROM users u
LEFT JOIN students s ON s.user_id = u.id
GROUP BY u.email;
```

### 2.4 Data-safety details

- **Parameterized SQL** (`%s` placeholders) everywhere, so user input can never
  change a query (no SQL injection).
- **Row locks (`SELECT … FOR UPDATE`)** when renaming or changing marks, so two
  requests can't overwrite each other mid-update.
- **Stale-edit check:** updating marks sends the *old* marks too. If the database
  value has changed since the page loaded, the API returns `409 Conflict`
  instead of silently overwriting.
- **Renaming** inserts the new name and deletes the old row in **one transaction**,
  so either both steps happen or neither does.
- Grades are **not stored**. They are calculated from marks on every request,
  so they can never go out of sync.

---

## 3. Backend (Flask API)

### 3.1 Files

```
backend/
├── app.py           # Flask app: config, security checks, routes, grading
├── database.py      # All SQL: connection, queries, schema setup
├── init_db.py       # CLI: py -m backend.init_db → creates tables
├── test_app.py      # 19 unit tests (database calls are mocked)
├── requirements.txt # Flask, Flask-Cors, psycopg, python-dotenv, gunicorn
└── .env.example     # Template for local secrets (real .env is git-ignored)
```

`app.py` handles HTTP (validating input, sessions, JSON). `database.py` handles
SQL only. Routes never write SQL directly.

### 3.2 API endpoints

| Method | Path | Purpose | Login needed |
|---|---|---|---|
| GET | `/api/health` | Checks the API and database are up | – |
| GET | `/api/auth/csrf` | Gets a CSRF token for the session | – |
| POST | `/api/auth/signup` | Creates a teacher account and signs in | – |
| POST | `/api/auth/login` | Signs in | – |
| GET | `/api/auth/me` | Current user (restores the session on reload) | – |
| POST | `/api/auth/logout` | Signs out | – |
| GET | `/api/students` | All my students | ✔ |
| GET | `/api/students/ranking` | Students sorted by marks, with rank + grade | ✔ |
| GET | `/api/students/statistics` | Total, average, highest, lowest, passed, failed | ✔ |
| GET | `/api/students/search?name=` | Search by name | ✔ |
| GET | `/api/students/<name>` | One student | ✔ |
| POST | `/api/students` | Add a student | ✔ |
| PUT | `/api/students/update-name` | Rename a student | ✔ |
| PUT | `/api/students/update-marks` | Change marks (with stale-edit check) | ✔ |
| DELETE | `/api/students/<name>` | Delete a student | ✔ |

**Grading scale** (`get_grade`): 90–100 A+, 80–89 A, 70–79 B, 60–69 C, 50–59 D,
40–49 E, below 40 Fail. The pass mark is 40.

### 3.3 Security

| Concern | How it's handled |
|---|---|
| Passwords | Hashed with Werkzeug `generate_password_hash`, checked with `check_password_hash` |
| Sessions | Flask signed cookie, **HTTP-only** (JavaScript can't read it), **Secure** in production, `SameSite=Lax`, expires after 7 days |
| CSRF | Every POST/PUT/DELETE must send an `X-CSRF-Token` header matching the session's token |
| Data isolation | Every student query includes `WHERE user_id = <logged-in user>` |
| Input validation | Email format, password 10–128 chars, name required and ≤ 100 chars, marks integer 0–100. Checked on the server even though the UI also checks |
| Secrets | `DATABASE_URL` and `SESSION_SECRET_KEY` come from environment variables, never from code |
| CORS | Only origins listed in `FRONTEND_ORIGINS` may call the API from a browser |

---

## 4. Frontend (React + TypeScript)

### 4.1 Files

```
frontend/
├── index.html        # Page shell, Inter font, favicon
├── vite.config.ts    # Dev server + /api proxy to Flask
├── vercel.json       # Production build settings + /api proxy to Render
└── src/
    ├── main.tsx      # Mounts <App />
    ├── App.tsx       # Dashboard: stats, table, search, add/edit/delete modals
    ├── AuthPage.tsx  # Login + sign-up screen with validation
    ├── ui.tsx        # Reusable pieces: Field, PasswordField, Modal, Alert, icons
    ├── api.ts        # All HTTP calls, CSRF handling, error handling, TypeScript types
    ├── index.css     # Design tokens (colours, radius, shadows, light/dark mode)
    └── App.css       # Component styles
```

### 4.2 Component structure

```mermaid
flowchart TD
    App["App<br/>(session + data state)"]
    App -->|not signed in| Auth["AuthPage<br/>login / sign-up"]
    App -->|signed in| Dash["Dashboard"]
    Dash --> Top["Top bar<br/>email · sign out"]
    Dash --> Stats["Stat cards<br/>total · average · pass rate · top score"]
    Dash --> Table["Student table<br/>search · rank · marks · grade · status"]
    Dash --> SM["StudentModal<br/>add / edit"]
    Dash --> DM["DeleteModal"]
    Auth & SM & DM --> UI["ui.tsx<br/>Field · PasswordField · Modal · Alert"]
    App & Auth & SM & DM --> API["api.ts"]
```

### 4.3 How the frontend talks to the backend (`api.ts`)

- One `request()` helper wraps `fetch` and always sends `credentials: "include"`
  so the session cookie goes along.
- Before the first POST/PUT/DELETE it fetches a CSRF token from `/api/auth/csrf`,
  caches it, and adds it as the `X-CSRF-Token` header.
- Error responses are turned into readable messages (the API's `{"error": "..."}`).
- A `401` on a student route fires an `auth-expired` event, and `App` returns to
  the login screen.

### 4.4 Validation in the UI

Fields show errors only after the user leaves the field or presses submit:

- **Login / sign-up:** valid email; password 10+ characters; confirm password must match.
- **Add / edit student:** name required, ≤ 100 chars, not a duplicate; marks a
  whole number from 0 to 100.
- Server errors (wrong password, duplicate email, conflicts) appear in a red alert
  inside the form or modal.

---

## 5. Request walkthrough: "Add student"

```mermaid
sequenceDiagram
    actor T as Teacher
    participant R as React (Vercel)
    participant F as Flask (Render)
    participant D as PostgreSQL (Neon)

    T->>R: Fill form, click "Add student"
    R->>R: Validate name + marks
    R->>F: POST /api/students {name, marks}<br/>cookie + X-CSRF-Token
    F->>F: Check CSRF token, read user_id from session
    F->>F: Validate input again
    F->>D: INSERT INTO students (user_id, name, marks)
    D-->>F: OK (or unique-name conflict)
    F-->>R: 201 {student, grade}
    R->>F: GET /ranking + /statistics
    F->>D: SELECT … WHERE user_id = ?
    D-->>F: rows
    F-->>R: JSON
    R->>T: Table + stats refresh, "Ali was added" toast
```

---

## 6. Deployment

| Piece | Platform | Key settings |
|---|---|---|
| Database | Neon | Free Postgres; connection string goes into Render as `DATABASE_URL` |
| API | Render web service | Build `pip install -r backend/requirements.txt`; start `gunicorn backend.app:app`; env: `DATABASE_URL`, `SESSION_SECRET_KEY`, `APP_ENV=production`, `FRONTEND_ORIGINS`, `PYTHON_VERSION` |
| Frontend | Vercel | Root directory `frontend`; `vercel.json` sets `npm run build` → `dist` and proxies `/api/*` to Render |

Both deploy automatically on every `git push` to `main` (one repo, two folders).

**Free-tier behaviour:** Render sleeps after about 15 minutes idle (the first request then
takes around 30–60 s), and Neon pauses when idle and wakes on the next query.
