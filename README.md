# Detect-and-mitigate-SQL-injection-

# GreenLeaf Microfinance: Secure Lending Portal

A deliberately small Flask + SQLite lending portal used to demonstrate security hardening, vulnerability discovery and fixing (IDOR and SQL injection), log detection and deployment for a fictional client, **GreenLeaf Microfinance Cooperative**.

> This is a demo project with sample data only. The intentionally vulnerable code shown in the reports exists for learning and is **not** present in the final version of the app.

## Contents

- [Features](#features)
- [Project structure](#project-structure)
- [Run locally](#run-locally)
- [Task 1: VM hardening](#task-1-vm-hardening)
- [Task 2: Portal](#task-2-mock-lending-portal)
- [Task 3: IDOR](#task-3-broken-access-control-idor)
- [Task 4: SQL injection](#task-4-sql-injection-in-search)
- [Task 5: Detection and alerts](#task-5-detection-and-alert-dashboard)
- [Task 6: Deployment and handover](#task-6-deployment-and-client-handover)
- [Test checklist](#test-checklist)

## Features

- User registration linked to an existing borrower record (by national ID)
- Login with bcrypt-hashed passwords
- Borrower dashboard (shows only the logged-in borrower's own record)
- Borrower detail page at `/borrower/<id>` with ownership check (403 for other borrowers)
- Loan search at `/search?name=` using parameterized SQL queries

## Project structure

```
greenleaf-lending-portal/
├── app.py                 # Flask application
├── greenleaf.db           # SQLite database (10 sample borrowers)
├── requirements.txt
├── templates/             # Jinja2 templates (login, register, dashboard, borrower, search, 403)
├── tests/                 # pytest tests (IDOR and SQL injection)
├── docs/                  # Screenshots and evidence
├── IDOR_report.md         # Task 3 report
├── SQLi_report.md         # Task 4 report
└── README.md
```

## Run locally

Requirements: Python 3.11+, Git.

```powershell
git clone <your-repo-url>
cd greenleaf-lending-portal
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
flask run
```

Open http://127.0.0.1:5000.

If you need to recreate the database, run the seed script that loads the 10 sample borrowers and users (adjust the file name to match your repo):

```powershell
python seed.py
```

Environment variables (optional):

| Variable | Purpose | Default |
|---|---|---|
| `SECRET_KEY` | Signs session cookies. **Set a strong value in production.** | `dev-only-change-me` |
| `DATABASE` | Path to the SQLite file | `greenleaf.db` next to `app.py` |

Search page: there is no menu link, so open `/search?name=<borrower name>` directly while logged in.

## Task 1: VM hardening

Ubuntu 22.04 VM (VirtualBox or WSL2) hardened for security testing.

Hardening checklist:

- [ ] All OS updates applied (`sudo apt update && sudo apt upgrade -y`)
- [ ] Non-root admin user created and added to `sudo`
- [ ] UFW enabled, allowing only SSH (22), HTTP (80) and HTTPS (443)
- [ ] SSH: `PasswordAuthentication no`, `PubkeyAuthentication yes`, root login disabled
- [ ] fail2ban installed with an active `sshd` jail
- [ ] SSH key login tested from a second session

Key commands:

```bash
sudo ufw allow 22/tcp && sudo ufw allow 80/tcp && sudo ufw allow 443/tcp
sudo ufw enable
sudo nano /etc/ssh/sshd_config      # PasswordAuthentication no, PubkeyAuthentication yes
sudo systemctl restart ssh
sudo apt install fail2ban -y
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

Proof screenshots: `docs/task1/` *(add your screenshots here)*

## Task 2: Mock lending portal

Flask + SQLite application with:

- Tables `users` (username, bcrypt password hash, borrower id) and `borrowers` (id, name, national ID, loan balance)
- 10 sample borrowers
- Routes: `/register`, `/login`, `/logout`, `/dashboard`, `/borrower/<id>`
- Passwords are never stored in plain text (`bcrypt.hashpw` / `bcrypt.checkpw`)

## Task 3: Broken access control (IDOR)

**Vulnerability:** the initial `/borrower/<id>` route did not check who owned the record, so any logged-in borrower could read another borrower's details by changing the number in the URL (for example `/borrower/2` while logged in as borrower 1).

**Fix:** the route compares the borrower id stored in the server-signed session with the id in the URL and returns **403 Forbidden** if they differ.

```python
if session.get("borrower_id") != borrower_id:
    abort(403)
```

**Evidence and tests:** see `IDOR_report.md` and the IDOR test in `tests/`.

## Task 4: SQL injection in /search

**Vulnerability:** the search endpoint originally built its SQL by concatenating user input:

```python
query = f"SELECT * FROM borrowers WHERE name = '{name}'"
```

The payload `' OR '1'='1` turned the query into
`SELECT * FROM borrowers WHERE name = '' OR '1'='1'`, which is always true, so **all borrowers** (including national IDs and loan balances) were returned.

**Fix:** a parameterized query. The SQL structure is fixed and the user value is passed separately as data.

```python
query = "SELECT * FROM borrowers WHERE name = ?"
rows = get_db().execute(query, (name,)).fetchall()
```

Parameterized queries are required because they keep user input separate from SQL code, so input can never change the structure or logic of the query.

**Evidence:**

| | Normal search | Injection payload |
|---|---|---|
| Before fix | `docs/sqli_before_normal.png` (1 row) | `docs/sqli_before_injection.png` (all 10 rows) |
| After fix | `docs/sqli_after_normal.png` (1 row) | `docs/sqli_after_injection.png` (0 rows) |

Full write-up: `SQLi_report.md`.

**Reproduce with curl** (replace the cookie with your own `session` cookie after logging in):

```powershell
curl.exe -G "http://127.0.0.1:5000/search" -b "session=<COOKIE>" --data-urlencode "name=' OR '1'='1"
```

**Unit tests:** `tests/test_sqli.py` confirms a normal search returns one row and the injection payload returns no rows and leaks no other borrower.

## Task 5: Detection and alert dashboard

*Planned.* A Python detection script runs as the `microdetect.service` systemd unit, tails the app's JSON log (`/var/log/microfinance/app.log`), and writes matches to `alerts.json`. A static `alerts.html` page fetches `alerts.json` every 10 seconds and shows timestamp, event type and affected user.

Start/stop (to be completed):

```bash
sudo systemctl enable --now microdetect.service
sudo systemctl status microdetect.service
sudo systemctl stop microdetect.service
```

## Task 6: Deployment and client handover

*Planned.* Deployment target: PythonAnywhere (free tier).

Deployment steps (to be completed):

1. Push the repository to GitHub.
2. Create a PythonAnywhere account and a new Flask web app.
3. Clone the repo, create a virtualenv, `pip install -r requirements.txt`.
4. Set `SECRET_KEY` as an environment variable and reload the web app.
5. Record a demo video (login, protected borrower view, search, alerts page).

Live URL: *(add after deployment)*
Demo video: *(add link)*

### Client handover note

*(To be finalized after Task 6.)* GreenLeaf's demo portal has been assessed for broken access control and SQL injection; both issues were reproduced, fixed and covered by automated tests. Before any real deployment, the client should: use a strong secret key, run behind HTTPS, add rate limiting and account lockout, review all other endpoints for similar issues, and repeat the assessment on the production platform.

Client sign-off: ______________________  Date: ____________

## Test checklist

Run all tests:

```powershell
pytest -v
```

- [ ] Registration and login work; passwords stored as bcrypt hashes
- [ ] Borrower 1 can open `/borrower/1`
- [ ] Borrower 1 receives **403** on `/borrower/2`
- [ ] `/search?name=<real name>` returns exactly one row
- [ ] `/search?name=' OR '1'='1` returns no rows
- [ ] All pytest tests pass
