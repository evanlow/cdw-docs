# CDW Administrator Guide

**Application:** Course Design Workbench (CDW)  
**Last Updated:** May 8, 2026  
**Audience:** System administrators and developers responsible for deploying, configuring, and maintaining the CDW application

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Initial Server Setup](#2-initial-server-setup)
   - [Clone the Repository](#21-clone-the-repository)
   - [Create and Activate the Virtual Environment](#22-create-and-activate-the-virtual-environment)
   - [Install Dependencies](#23-install-dependencies)
   - [Configure Environment Variables](#24-configure-environment-variables)
   - [Verify Data Files Are Present](#25-verify-data-files-are-present)
3. [Database Initialisation](#3-database-initialisation)
   - [How the Database Is Created](#31-how-the-database-is-created)
   - [Manually Initialise the Database](#32-manually-initialise-the-database)
   - [Verify the Database](#33-verify-the-database)
4. [User Account Management](#4-user-account-management)
   - [Create a New User](#41-create-a-new-user)
   - [Create Multiple Users in Bulk](#42-create-multiple-users-in-bulk)
   - [List All Users](#43-list-all-users)
   - [Reset a User's Password](#44-reset-a-users-password)
   - [Disable a User Account](#45-disable-a-user-account)
   - [Re-enable a User Account](#46-re-enable-a-user-account)
   - [Delete a User Account](#47-delete-a-user-account)
   - [Change a User's Username or Email](#48-change-a-users-username-or-email)
   - [Promote a User to Admin](#49-promote-a-user-to-admin)
   - [Revoke Admin Privileges](#410-revoke-admin-privileges)
   - [Using the Web Admin Panel](#411-using-the-web-admin-panel)
5. [Project Record Management](#5-project-record-management)
   - [List All Projects](#51-list-all-projects)
   - [List Projects for a Specific User](#52-list-projects-for-a-specific-user)
   - [Delete a Specific Project](#53-delete-a-specific-project)
   - [Delete All Projects for a User](#54-delete-all-projects-for-a-user)
6. [Starting the Application](#6-starting-the-application)
   - [Development Server](#61-development-server)
   - [Production Server (Gunicorn)](#62-production-server-gunicorn)
7. [Data File Management](#7-data-file-management)
   - [TSC/CCS Catalogue File](#71-tscccs-catalogue-file)
   - [Unique Skills List File](#72-unique-skills-list-file)
   - [TSC-to-Unique-Skills Mapping File](#73-tsc-to-unique-skills-mapping-file)
   - [Course Proposal Template File](#74-course-proposal-template-file)
   - [Replacing Data Files Without Downtime](#75-replacing-data-files-without-downtime)
8. [CASL Dataset Versioning](#8-casl-dataset-versioning)
   - [Overview](#81-overview)
   - [Registering a New CASL Version (Web UI)](#82-registering-a-new-casl-version-web-ui)
   - [Activating a Version](#83-activating-a-version)
   - [Updating the CASL List Safely (Step-by-Step)](#84-updating-the-casl-list-safely-step-by-step)
   - [Viewing the CASL Version on a Project](#85-viewing-the-casl-version-on-a-project)
   - [Managing Versions via Flask Shell](#86-managing-versions-via-flask-shell)
9. [Database Maintenance](#9-database-maintenance)
   - [Locating the Database File](#91-locating-the-database-file)
   - [Taking a Backup](#92-taking-a-backup)
   - [Restoring a Backup](#93-restoring-a-backup)
   - [Inspecting the Database Directly](#94-inspecting-the-database-directly)
   - [Wiping and Reinitialising the Database](#95-wiping-and-reinitialising-the-database)
10. [Running the Test Suite](#10-running-the-test-suite)
11. [Logs and Diagnostics](#11-logs-and-diagnostics)
12. [Security Hardening Checklist](#12-security-hardening-checklist)
13. [Upgrading the Application](#13-upgrading-the-application)
14. [Troubleshooting](#14-troubleshooting)

---

## 1. Prerequisites

Before setting up CDW, confirm the following are installed on the server:

| Requirement | Minimum version | Check command |
|---|---|---|
| Python | 3.11+ | `python --version` |
| Git | Any recent | `git --version` |
| pip | Bundled with Python | `pip --version` |

CDW uses a **Python virtual environment** stored inside the project folder. No system-wide pip installs are needed beyond Python itself.

> **Windows note:** All shell commands in this guide use PowerShell (`pwsh`). If you are on Linux/macOS, replace `.\Scripts\Activate.ps1` with `source Scripts/activate` and `.\Scripts\python.exe` with `./Scripts/python`.

---

## 2. Initial Server Setup

### 2.1 Clone the Repository

```powershell
git clone https://github.com/evanlow/cdw.git
cd cdw
```

---

### 2.2 Create and Activate the Virtual Environment

The repository does not include a virtual environment — you must create one after cloning.

**Create the virtual environment** (once only):

```powershell
python -m venv .
```

This creates four items at the project root:

```
cdw/
  Scripts/       <-- venv executables (Windows) / bin/ (Linux/macOS)
  Lib/           <-- installed packages
  Include/       <-- C headers
  pyvenv.cfg     <-- venv metadata
```

**Activate it:**

```powershell
.\Scripts\Activate.ps1
```

Your prompt will change to `(cdw) PS ...` to confirm activation.

To verify the correct Python is active:

```powershell
python -c "import sys; print(sys.executable)"
# Expected: ...\cdw\Scripts\python.exe
```

> **If the venv already exists** (all four items above are present), skip creation and simply activate it.

---

### 2.3 Install Dependencies

With the venv active:

```powershell
pip install -r requirements.txt
```

This installs the following packages:

| Package | Purpose |
|---|---|
| `Flask` | Web framework |
| `Flask-WTF` | CSRF protection for all POST/PUT/DELETE routes |
| `Flask-SQLAlchemy` | ORM / database layer |
| `Flask-Login` | Session-based authentication |
| `Flask-Limiter` | Rate limiting (brute-force protection on login and admin endpoints) |
| `Werkzeug` | Password hashing utilities |
| `openpyxl` | Excel file generation (exports) |
| `pandas` | Excel file reading (TSC catalogue) |
| `python-dotenv` | Load `.env` file into environment variables |
| `openai` | OpenAI API client (AI-assisted generation — optional) |

Verify installation succeeded:

```powershell
pip list | Select-String "Flask|openpyxl|pandas"
```

---

### 2.4 Configure Environment Variables

Create a `.env` file at the project root. This file is **git-ignored** and contains secrets and environment-specific settings.

```powershell
New-Item -Name ".env" -ItemType File
```

Populate it with at minimum:

```
SECRET_KEY=<replace-with-a-long-random-string>
DATABASE_URL=sqlite:///instance/cdw.db
APP_ENV=development
```

**Generating a strong `SECRET_KEY`:**

```powershell
.\Scripts\python.exe -c "import secrets; print(secrets.token_hex(32))"
```

Copy the output and paste it as the value of `SECRET_KEY`.

**Variable reference:**

| Variable | Required | Description | Default if missing |
|---|---|---|---|
| `SECRET_KEY` | **Yes (production)** | Signs Flask session cookies. Must be kept secret. Rotate it to invalidate all active sessions. | `dev-secret-key-change-before-production` (INSECURE) |
| `DATABASE_URL` | No | SQLAlchemy URI for the database. | `sqlite:///instance/cdw.db` |
| `APP_ENV` | No | Used by `run.py` to choose development vs production settings for the built-in Flask server. `production` disables debug mode and makes `run.py` bind `0.0.0.0`; other values use development mode with debug on and bind `127.0.0.1`. If you start the app with Gunicorn or another WSGI server, host/port binding comes from that server's command or configuration instead. | `development` |
| `FLASK_PORT` | No | Port for the built-in Flask development server when starting via `run.py`. Does not control the bind port for Gunicorn or other WSGI servers. | `5000` |
| `OPENAI_API_KEY` | No | OpenAI API key. When set, the Generate workflow uses GPT-4o-mini to produce course proposals. When absent or if the API call fails, the rule-based generator is used automatically. | *(absent — rule-based fallback active)* |

**Sample `.env` for local development:**

```
SECRET_KEY=<replace-with-a-long-random-string>
DATABASE_URL=sqlite:///instance/cdw.db
APP_ENV=development
```

**Sample `/etc/cdw.env` (or project `.env`) for AWS production:**

> **Note:** If you store production variables in `/etc/cdw.env`, update the systemd unit's `EnvironmentFile=` setting to `/etc/cdw.env` instead of `/home/ec2-user/cdw/.env`. If you keep using the project `.env`, leave `EnvironmentFile=` pointing at that file.

```
APP_ENV=production
FLASK_PORT=5000
SECRET_KEY=<generate-with-python-c-import-secrets-print-secrets-token-hex-32>
DATABASE_URL=postgresql://cdw_admin:<password>@<rds-endpoint>:5432/cdw_db
```

> **Critical:** Never deploy with the default `SECRET_KEY`. Any user who knows the default key can forge session cookies and impersonate any account.

---

### 2.5 Verify Data Files Are Present

Four Excel files must exist in the `data/` directory before starting the server:

```
data/
  jobsandskills-skillsfuture-skills-framework-dataset.xlsx         <-- TSC/CCS catalogue
  jobsandskills-skillsfuture-unique-skills-list.xlsx               <-- Unique Skills list
  jobsandskills-skillsfuture-tsc-to-unique-skills-mapping.xlsx     <-- TSC-to-Unique Skills map
  course_proposal_form_22dec2025.xlsx                              <-- Export template
```

Check they are present:

```powershell
Test-Path "data\jobsandskills-skillsfuture-skills-framework-dataset.xlsx"
Test-Path "data\jobsandskills-skillsfuture-unique-skills-list.xlsx"
Test-Path "data\jobsandskills-skillsfuture-tsc-to-unique-skills-mapping.xlsx"
Test-Path "data\course_proposal_form_22dec2025.xlsx"
# All should print: True
```

If any file is missing:
- **TSC/CCS catalogue** — the application will start but the TSC Browser will show no entries and generation will fail for all codes. Obtain the file from SkillsFuture Singapore and place it at the path above.
- **Unique Skills list / TSC mapping** — the application will start but the Non-WSQ CASL threshold check (`_casl_coverage`) will be skipped and `get_all_unique_skills()` will return an empty list. These files are obtained from SkillsFuture Singapore. The application is otherwise functional without them.
- **Export template** — the Export download endpoint will fail. Obtain the official SSG Course Proposal form and place it at the path above.

---

## 3. Database Initialisation

### 3.1 How the Database Is Created

CDW uses **SQLite**, stored as a single file at:

```
instance/cdw.db
```

The `instance/` directory is git-ignored. The database file is created automatically the first time the app starts — `db.create_all()` is called inside the app factory (`app/__init__.py`) on every startup and is a safe no-op if tables already exist.

**Tables created automatically:**

| Table | Model | Description |
|---|---|---|
| `users` | `User` | Application user accounts |
| `projects` | `Project` | Saved course proposal drafts |

**`projects` table columns of note:**

| Column | Type | Description |
|---|---|---|
| `course_type` | TEXT | Persisted course type string (e.g. `"Non-WSQ CASL"`). Also written into `generated_content['course_type']`. |
| `selected_unique_skills` | TEXT (JSON) | List of Unique Skill names selected for a Non-WSQ CASL proposal. Defaults to `[]`. |
| `funding_intent` | TEXT (JSON) | Funding tier intent data. Defaults to `{}`. |
| `endorsement_evidence` | TEXT (JSON) | CEB endorsement evidence data. Defaults to `{}`. |
| `custom_competencies` | TEXT (JSON) | Provider-defined custom competencies for Non-WSQ courses. Each entry is a dict with `title`, `description`, `proficiency_level`, and `_custom: true`. Defaults to `[]`. |
| `tsc_mappings` | TEXT (JSON) | TSC traceability mappings — one entry per selected TSC (excluding `CUSTOM` entries). Each entry maps the TSC code and title to its learning outcomes with `lo_id`, `bloom_level`, `unit`, and derived `assessment` mode. Built automatically at generation time. Defaults to `[]`. |
| `workflow_mode` | TEXT | Design workflow used to create this project. Either `"compliance"` (generated via the standard TSC catalogue path) or `"creative"` (generated via Creative Mode starting from learning outcomes). Defaults to `"compliance"`. |
| `seed_learning_outcomes` | TEXT (JSON) | Learning outcomes entered in the Creative Mode form. Stored as a JSON array of strings. Used to guide content generation when `workflow_mode = "creative"`. Defaults to `[]`. |

---

### 3.2 Manually Initialise the Database

If you need to trigger initialisation without starting the web server (e.g. in a setup script or CI pipeline):

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
app = create_app()
with app.app_context():
    db.create_all()
    print('Database initialised.')
"
```

This creates `instance/cdw.db` and both tables if they do not already exist.

---

### 3.3 Verify the Database

Confirm the database file exists and both tables are present:

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
from sqlalchemy import inspect
app = create_app()
with app.app_context():
    inspector = inspect(db.engine)
    tables = inspector.get_table_names()
    print('Tables:', tables)
"
# Expected output: Tables: ['projects', 'users']
```

---

## 4. User Account Management

Self-registration is disabled by design. All user accounts are created and managed by an administrator via the Flask shell commands below.

All commands use direct execution against the project venv — no web server needs to be running.

---

### 4.1 Create a New User

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
from app.models import User

app = create_app()
with app.app_context():
    # Check username is not already taken
    if User.query.filter_by(username='alice').first():
        print('ERROR: Username already exists.')
    else:
        u = User(username='alice', email='alice@example.com')
        u.set_password('StrongPassword123!')
        db.session.add(u)
        db.session.commit()
        print(f'User created: id={u.id}, username={u.username}, email={u.email}')
"
```

**Field rules:**

| Field | Column | Max length | Constraints |
|---|---|---|---|
| `username` | `users.username` | 64 chars | Unique, indexed, NOT NULL |
| `email` | `users.email` | 120 chars | Unique, indexed, NOT NULL |
| `password` | `users.password_hash` (via `set_password()`) | 256 chars (hash) | Never stored in plaintext |

> **Always use `set_password()`** — never assign to `password_hash` directly. `set_password()` calls Werkzeug's `generate_password_hash()` which applies bcrypt hashing internally.

---

### 4.2 Create Multiple Users in Bulk

Save the following as a one-off script and run it once:

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
from app.models import User

USERS = [
    ('alice',   'alice@example.com',   'Password123!'),
    ('bob',     'bob@example.com',     'Password456!'),
    ('charlie', 'charlie@example.com', 'Password789!'),
]

app = create_app()
with app.app_context():
    created = 0
    skipped = 0
    for username, email, password in USERS:
        if User.query.filter_by(username=username).first():
            print(f'  SKIP  {username} (already exists)')
            skipped += 1
            continue
        u = User(username=username, email=email)
        u.set_password(password)
        db.session.add(u)
        created += 1
        print(f'  ADD   {username}')
    db.session.commit()
    print(f'Done: {created} created, {skipped} skipped.')
"
```

---

### 4.3 List All Users

```powershell
.\Scripts\python.exe -c "
from app import create_app
from app.models import User

app = create_app()
with app.app_context():
    users = User.query.order_by(User.id).all()
    if not users:
        print('No users found.')
    else:
        print(f'{'ID':<5} {'Username':<20} {'Email':<35} {'Active':<8} {'Admin':<7} {'Created'}')
        print('-' * 80)
        for u in users:
            print(f'{u.id:<5} {u.username:<20} {u.email:<35} {str(u.is_active):<8} {str(u.is_admin):<7} {u.created_at.strftime(\"%Y-%m-%d %H:%M\")}')
"
```

---

### 4.4 Reset a User's Password

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
from app.models import User

TARGET_USERNAME = 'alice'
NEW_PASSWORD    = 'NewStrongPassword99!'

app = create_app()
with app.app_context():
    u = User.query.filter_by(username=TARGET_USERNAME).first()
    if not u:
        print(f'ERROR: User {TARGET_USERNAME!r} not found.')
    else:
        u.set_password(NEW_PASSWORD)
        db.session.commit()
        print(f'Password reset for user: {u.username}')
"
```

Inform the user of their new password through a secure out-of-band channel (e.g. in person or encrypted email). Ask them to change it after first login (no forced change UI currently exists — this can be reminded manually).

---

### 4.5 Disable a User Account

Disabling prevents login without deleting any data. Use this for leavers or suspended accounts.

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
from app.models import User

TARGET_USERNAME = 'alice'

app = create_app()
with app.app_context():
    u = User.query.filter_by(username=TARGET_USERNAME).first()
    if not u:
        print(f'ERROR: User {TARGET_USERNAME!r} not found.')
    elif not u.is_active:
        print(f'User {u.username} is already disabled.')
    else:
        u.is_active = False
        db.session.commit()
        print(f'Account disabled: {u.username}')
"
```

A disabled user who attempts to log in will see the generic "Invalid username or password" error. Their data is fully preserved.

---

### 4.6 Re-enable a User Account

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
from app.models import User

TARGET_USERNAME = 'alice'

app = create_app()
with app.app_context():
    u = User.query.filter_by(username=TARGET_USERNAME).first()
    if not u:
        print(f'ERROR: User {TARGET_USERNAME!r} not found.')
    elif u.is_active:
        print(f'User {u.username} is already active.')
    else:
        u.is_active = True
        db.session.commit()
        print(f'Account re-enabled: {u.username}')
"
```

---

### 4.7 Delete a User Account

> **Warning:** This is permanent and irreversible. Deleting a user also permanently deletes all their saved Project records via cascade delete. Take a database backup first (see [Section 9.2](#92-taking-a-backup)).

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
from app.models import User

TARGET_USERNAME = 'alice'

app = create_app()
with app.app_context():
    u = User.query.filter_by(username=TARGET_USERNAME).first()
    if not u:
        print(f'ERROR: User {TARGET_USERNAME!r} not found.')
    else:
        project_count = u.projects.count()
        db.session.delete(u)
        db.session.commit()
        print(f'Deleted user {TARGET_USERNAME!r} and {project_count} associated project(s).')
"
```

---

### 4.8 Change a User's Username or Email

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
from app.models import User

TARGET_USERNAME  = 'alice'
NEW_USERNAME     = 'alice_smith'   # set to None to leave unchanged
NEW_EMAIL        = 'alice.smith@example.com'  # set to None to leave unchanged

app = create_app()
with app.app_context():
    u = User.query.filter_by(username=TARGET_USERNAME).first()
    if not u:
        print(f'ERROR: User {TARGET_USERNAME!r} not found.')
    else:
        if NEW_USERNAME:
            # Confirm uniqueness before updating
            if User.query.filter_by(username=NEW_USERNAME).first():
                print(f'ERROR: Username {NEW_USERNAME!r} is already taken.')
            else:
                u.username = NEW_USERNAME
        if NEW_EMAIL:
            if User.query.filter_by(email=NEW_EMAIL).first():
                print(f'ERROR: Email {NEW_EMAIL!r} is already registered.')
            else:
                u.email = NEW_EMAIL
        db.session.commit()
        print(f'Updated: username={u.username}, email={u.email}')
"
```

> **Note:** Changing a username invalidates that user's active session. They will be redirected to the login page on their next request and must log in with the new username.

---

### 4.9 Promote a User to Admin

Admin users can manage all user accounts from the web-based Admin panel (`/admin`).

**First-time setup** — promote an existing user via the Flask shell:

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
from app.models import User

TARGET_USERNAME = 'alice'

app = create_app()
with app.app_context():
    u = User.query.filter_by(username=TARGET_USERNAME).first()
    if not u:
        print(f'ERROR: User {TARGET_USERNAME!r} not found.')
    else:
        u.is_admin = True
        db.session.commit()
        print(f'User {u.username!r} is now an admin.')
"
```

After the first admin is created, subsequent admins can be promoted from the web Admin panel.

---

### 4.10 Revoke Admin Privileges

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
from app.models import User

TARGET_USERNAME = 'alice'

app = create_app()
with app.app_context():
    u = User.query.filter_by(username=TARGET_USERNAME).first()
    if not u:
        print(f'ERROR: User {TARGET_USERNAME!r} not found.')
    else:
        u.is_admin = False
        db.session.commit()
        print(f'Admin privileges removed from {u.username!r}.')
"
```

> **Warning:** Ensure at least one admin account remains. The system does not prevent revoking admin privileges from the last admin via the shell.

---

### 4.11 Using the Web Admin Panel

Once at least one user has been promoted to admin (see §4.9), the web-based **Admin Panel** is available at `/admin`.

Admin users see an **Admin** link in the navigation bar. The panel provides:

| Feature | Path | Description |
|---|---|---|
| Dashboard | `/admin/` | User/project counts and recent activity |
| User list | `/admin/users` | Search, view, and manage all user accounts |
| Create user | `/admin/users/new` | Add a new user account via a web form |
| Edit user | `/admin/users/<id>/edit` | Modify username, email, and admin status |
| Reset password | `/admin/users/<id>/reset-password` | Generate a temporary password |
| Toggle active | `/admin/users/<id>/toggle-active` | Enable or disable an account |
| Delete user | `/admin/users/<id>/delete` | Remove a user and all their projects |

**Security rules:**
- Admins cannot delete or deactivate their own account (prevents lockout).
- Admins cannot remove their own admin privileges from the web panel.
- All admin actions are logged to `instance/logs/cdw.log`.
- Non-admin users receive a 403 Forbidden error on all `/admin/*` routes.

---

## 5. Project Record Management

Projects are saved course proposal drafts linked to user accounts. They are created automatically during the TSC selection and generation workflow. Users choose a **course type** at Step 1 of the workflow; this is stored in the session and written to the exported CP Form.

The four active course types are: **Non-WSQ** (default, stored internally as `"Non-WSQ CASL"`), **WSQ Singular**, **WSQ Integrated**, and **WSQ Full Qualification**. **Non-WSQ CEB-endorsed** is a legacy type — it can no longer be newly selected via the UI but is fully supported for existing projects (regeneration and export). The selected type is persisted in both the `project.course_type` model column and in the `project.content["course_type"]` JSON field, and is also written to cell C4 of Sheet `1 - Course Particulars` on export.

**Proposal output format by type:**
- **WSQ types** (Singular, Integrated, Full Qualification) — the proposal contains a `curriculum` list (LU/LO/K&A grid). Sheet `3 - Instructional Design` is populated with LU/LO rows.
- **Non-WSQ types** (CASL, CEB-endorsed) — the proposal contains a `day_plan` list (day-based lesson plan). Sheet `3 - Instructional Design` is populated with Day 1, Day 2 … rows.

**Non-WSQ CASL unique skills:**  
For **Non-WSQ CASL** proposals, the generator adds two additional advisory fields to the proposal content:
- `unique_skills` — list of Unique Skill names associated with the selected TSCs (from the TSC-to-Unique Skills mapping file). Also persisted in the `project.selected_unique_skills` column.
- `_casl_coverage` — dict with CASL threshold advisory data: `casl_coverage` (float 0–1), `meets_threshold` (bool), `casl_count` (int), `total_count` (int). A course must meet ≥ 50% CASL coverage for Tier 2 funding eligibility. This field is informational at generation time (generation is not blocked), but **at export time the threshold is enforced** — a Tier 2 CASL-route proposal with coverage below 50% will have its Excel download blocked until the threshold is met.

Users can manage their own projects through the **Projects** UI (`/projects/`). The commands below are for administrative inspection and bulk operations.

---

### 5.1 List All Projects

```powershell
.\Scripts\python.exe -c "
from app import create_app
from app.models import Project, User

app = create_app()
with app.app_context():
    projects = Project.query.order_by(Project.id).all()
    if not projects:
        print('No projects found.')
    else:
        print(f'{'ID':<5} {'User':<15} {'Name':<35} {'TSC count':<10} {'Created'}')
        print('-' * 85)
        for p in projects:
            owner = User.query.get(p.user_id)
            username = owner.username if owner else '(deleted)'
            print(f'{p.id:<5} {username:<15} {p.name[:34]:<35} {len(p.tsc_codes):<10} {p.created_at.strftime(\"%Y-%m-%d %H:%M\")}')
"
```

---

### 5.2 List Projects for a Specific User

```powershell
.\Scripts\python.exe -c "
from app import create_app
from app.models import Project, User

TARGET_USERNAME = 'alice'

app = create_app()
with app.app_context():
    u = User.query.filter_by(username=TARGET_USERNAME).first()
    if not u:
        print(f'ERROR: User {TARGET_USERNAME!r} not found.')
    else:
        projects = u.projects.all()
        print(f'Projects for {u.username}: {len(projects)} total')
        for p in projects:
            print(f'  id={p.id}  name={p.name!r}  tsc_codes={p.tsc_codes}  created={p.created_at.strftime(\"%Y-%m-%d %H:%M\")}')
"
```

---

### 5.3 Delete a Specific Project

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
from app.models import Project

PROJECT_ID = 7   # Replace with the target project ID

app = create_app()
with app.app_context():
    p = Project.query.get(PROJECT_ID)
    if not p:
        print(f'ERROR: Project id={PROJECT_ID} not found.')
    else:
        print(f'Deleting project: id={p.id}, name={p.name!r}')
        db.session.delete(p)
        db.session.commit()
        print('Deleted.')
"
```

---

### 5.4 Delete All Projects for a User

> **Warning:** Irreversible. Back up the database first.

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
from app.models import Project, User

TARGET_USERNAME = 'alice'

app = create_app()
with app.app_context():
    u = User.query.filter_by(username=TARGET_USERNAME).first()
    if not u:
        print(f'ERROR: User {TARGET_USERNAME!r} not found.')
    else:
        count = u.projects.count()
        u.projects.delete()
        db.session.commit()
        print(f'Deleted {count} project(s) for user {u.username!r}.')
"
```

---

## 6. Starting the Application

### 6.1 Development Server

Use for local development and testing only. Never expose this to the internet.

```powershell
# Activate venv first (or use Scripts\python.exe directly)
.\Scripts\Activate.ps1

$env:APP_ENV = "development"
python run.py
```

The server starts at `http://localhost:5000` with:
- **Debug mode on** — detailed error pages and interactive debugger enabled (exposes internal details — development only).
- **Auto-reloader off by default** — to avoid SQLite file-lock issues on Windows. To enable auto-reload on code changes, set `FLASK_USE_RELOADER` before starting:
  ```powershell
  $env:FLASK_USE_RELOADER = "true"
  python run.py
  ```

To run in production mode locally (debug off, reloader off, binds `0.0.0.0`):

```powershell
$env:APP_ENV = "production"
python run.py
```

To use a custom port:

```powershell
$env:FLASK_PORT = "8080"
python run.py
```

Alternatively, using Flask's CLI:

```powershell
.\Scripts\flask.exe --app "app:create_app()" run --debug
```

---

### 6.2 Production Server (Gunicorn)

For production deployments on Linux/macOS, use Gunicorn (not included in `requirements.txt` — install separately):

```bash
pip install gunicorn
gunicorn "app:create_app('production')" --bind 0.0.0.0:8000 --workers 2
```

**Recommended Gunicorn settings:**

| Flag | Recommended value | Notes |
|---|---|---|
| `--bind` | `0.0.0.0:8000` | Or `127.0.0.1:8000` if behind a reverse proxy |
| `--workers` | `2–4` | Rule of thumb: `(2 × CPU cores) + 1` |
| `--timeout` | `180` | Must exceed the longest request (AI-backed course generation) |
| `--log-level` | `info` | Use `warning` in high-traffic production environments |

> **Production checklist before going live:** see [Section 11](#11-security-hardening-checklist).

---

## 7. Data File Management

### 7.1 TSC/CCS Catalogue File

**Path:** `data/jobsandskills-skillsfuture-skills-framework-dataset.xlsx`  
**Sheet used:** `TSC_CCS_K&A`

This file is read once at server startup and cached in memory for the lifetime of the process. Updating the file requires **restarting the server** to take effect. Both TSC entries and CCS (Core Competency Skill) entries are loaded from this sheet — TSC rows are identified by `TSC_CCS Type == "tsc"` and CCS rows by `TSC_CCS Type == "ccs"`.

**To update the catalogue:**

1. Obtain the new dataset file from SkillsFuture Singapore.
2. Confirm the sheet name is still `TSC_CCS_K&A` and required columns are present:
   - `TSC_CCS Type`, `TSC_CCS Code`, `Sector`, `TSC_CCS Category`, `TSC_CCS Title`, `TSC_CCS Description`, `Proficiency Level`, `Knowledge / Ability Items`, `Knowledge / Ability Classification`
3. Replace the existing file:
   ```powershell
   Copy-Item "path\to\new_dataset.xlsx" "data\jobsandskills-skillsfuture-skills-framework-dataset.xlsx"
   ```
4. Restart the server.

**Validate the new file loads correctly** (before restarting the live server):

```powershell
.\Scripts\python.exe -c "
from app import create_app
from app.services.tsc_service import get_all_tscs, get_all_ccs

app = create_app()
with app.app_context():
    tscs = get_all_tscs()
    ccs  = get_all_ccs()
    print(f'TSC entries loaded: {len(tscs)}')
    print(f'CCS entries loaded: {len(ccs)}')
    if tscs:
        print(f'First TSC: {tscs[0][\"code\"]} -- {tscs[0][\"title\"]}')
"
```

---

### 7.2 Unique Skills List File

**Path:** `data/jobsandskills-skillsfuture-unique-skills-list.xlsx`  
**Sheet used:** `Unique Skills List`

This file lists all Unique Skills recognised by SkillsFuture, including whether each skill is a CASL skill (`CASL Skills` column) or an Emerging skill (`Emerging Skills` column). It is read once at startup and cached in memory.

**Required columns in sheet `Unique Skills List`:**

| Column | Description |
|---|---|
| `parent_skill_title` | Unique Skill name (primary key used throughout the system) |
| `parent_skill_description` | Full description of the skill |
| `skill_type` | Internal type classification |
| `Emerging Skills` | `True`/`False` — whether this is an Emerging skill |
| `CASL Skills` | `True`/`False` — whether this skill is on the CASL list |

**Validate the file loads correctly:**

```powershell
.\Scripts\python.exe -c "
import app.services.tsc_service as svc
svc.load_unique_skills_data()
print('Unique Skills loaded:', len(svc._UNIQUE_SKILLS))
casl_count = sum(1 for s in svc._UNIQUE_SKILLS if s['is_casl'])
print('CASL skills:', casl_count)
"
```

**To update the file:** Replace it at the path above and restart the server. Ensure the sheet name and required column names are unchanged.

---

### 7.3 TSC-to-Unique-Skills Mapping File

**Path:** `data/jobsandskills-skillsfuture-tsc-to-unique-skills-mapping.xlsx`  
**Sheet used:** `TSC to Unique Skill Mapping`

This file maps TSC codes to their associated Unique Skill names. It is used when generating Non-WSQ CASL proposals to determine which Unique Skills apply and to compute the CASL coverage ratio.

**Required columns in sheet `TSC to Unique Skill Mapping`:**

| Column | Description |
|---|---|
| `tsc_code` | TSC code (e.g. `ACC-ACE-3007-1.1`) |
| `parent_skill_title` | Unique Skill name (must match an entry in the Unique Skills list) |
| `sector_title` | Sector label |
| `skill_11k_title` | Associated skill title |
| `proficiency_level` | Proficiency level integer |
| `skill_type` | Internal type classification |
| `Emerging Skills` | `True`/`False` |
| `CASL Skills` | `True`/`False` |

**Validate the mapping loads correctly:**

```powershell
.\Scripts\python.exe -c "
import app.services.tsc_service as svc
svc.load_unique_skills_data()
print('TSC codes mapped:', len(svc._TSC_TO_UNIQUE))
"
```

**To update the file:** Replace it at the path above and restart the server.

---

### 7.4 Course Proposal Template File

**Path:** `data/course_proposal_form_22dec2025.xlsx`

This is the official SSG form. It is opened fresh for each export request, populated, and streamed to the browser. The original is never modified.

**To update the template** (e.g. when SSG releases a new version):

1. Obtain the updated template from SSG.
2. Verify the sheet names and input cell positions match what `excel_gen.py` expects:
   - Sheet `1 - Course Particulars`: cells C3, C4, C6, C7, C10–C79
   - Sheet `2 - Background`: cells C3, C5, C7, C9, C11 (note: these cells are inside merged ranges starting at column B — the service writes to them via a MergedCell-safe write path; no action needed unless row positions change)
   - Sheet `3 - Instructional Design`: columns B–H, data rows starting at row 15 (WSQ: LU/LO grid; Non-WSQ: Day-plan layout)
   - Sheet `3 - Methodologies`: columns B–O, data rows starting at row 7
3. If any cell positions have changed, update the constants in `app/services/excel_gen.py` accordingly and run the smoke tests:
   ```powershell
   .\Scripts\python.exe tests/run_all_smoke.py
   ```
4. Replace the file:
   ```powershell
   Copy-Item "path\to\new_template.xlsx" "data\course_proposal_form_22dec2025.xlsx"
   ```

---

### 7.5 Replacing Data Files Without Downtime

For zero-downtime updates (production with multiple workers):

1. Copy the new file to a temporary path:
   ```powershell
   Copy-Item "new_dataset.xlsx" "data\new_dataset.xlsx"
   ```
2. Atomically rename it over the old file:
   ```powershell
   Move-Item -Force "data\new_dataset.xlsx" "data\jobsandskills-skillsfuture-skills-framework-dataset.xlsx"
   ```
3. Perform a graceful server restart (e.g. `kill -HUP <gunicorn pid>` on Linux) so workers reload the file.

Apply the same rename-then-restart procedure for the Unique Skills list and TSC-to-Unique-Skills mapping files.

---

## 8. CASL Dataset Versioning

### 8.1 Overview

CDW tracks which version of the CASL / Skills Framework dataset was active when each course proposal was generated. This ensures:

- **Auditability:** Each project record shows exactly which CASL list was used for route recommendation.
- **No silent overwrite:** Loading a new CASL file creates a new version record; prior data is never deleted.
- **Lifecycle management:** Versions can be `upcoming` (staged), `active` (current), or `archived` (retired).

The `casl_versions` database table stores version metadata. Each `Project` row has a `casl_version_id` foreign key stamped at generation time. The FK is set to `NULL` on old projects (created before versioning was introduced) — these are treated as using an untracked version.

---

### 8.2 Registering a New CASL Version (Web UI)

1. Log in as an admin user and navigate to **Admin → CASL Versions** (or `/admin/casl-versions`).
2. Click **Add Version**.
3. Fill in the form:
   - **Label** *(required)*: A clear, human-readable name, e.g. `"Skills Framework 2.0 (Jan 2026)"`.
   - **Status**: Choose `Upcoming` while you validate the new file; change to `Active` when ready.
   - **Effective Date**: The date from which this version is (or was) the official list.
   - **Source Filename**: The original Excel filename, e.g. `casl_list_jan2026.xlsx`.
   - **Notes**: Any change summary, data source notes, or review observations.
4. Click **Save Version**.

> **Creating a new version does not overwrite existing records.** Each import is stored as a separate row so historical data is always preserved.

---

### 8.3 Activating a Version

Click **Activate** next to any `Upcoming` or `Archived` version in the list. This:

1. Sets that version's status to `active`.
2. Sets all previously `active` versions to `archived`.

No data is deleted. The activation is instantaneous — no server restart is required. New proposals generated after activation will be stamped with the new version ID.

---

### 8.4 Updating the CASL List Safely (Step-by-Step)

Follow this procedure to safely update the CASL / Skills Framework data files:

1. **Back up the database** (see [Section 9.2](#92-taking-a-backup)).

2. **Place the new data file** in the `data/` directory.  Use a new filename to avoid conflicts:
   ```powershell
   Copy-Item "path\to\casl_list_jan2026.xlsx" "data\casl_list_jan2026.xlsx"
   ```

3. **Update `_UNIQUE_SKILLS_PATH` and `_TSC_MAPPING_PATH`** in `app/services/tsc_service.py` if the filename has changed, or replace the existing file in-place.

4. **Register a new CASL version** via the Admin UI with status `Upcoming` and the effective date of the new list.

5. **Restart the application** so the new file is loaded into the in-memory cache:
   ```bash
   kill -HUP <gunicorn_pid>
   # or
   sudo systemctl restart cdw
   ```

6. **Validate the new data** loads correctly:
   ```powershell
   .\Scripts\python.exe -c "
   from app import create_app
   from app.services.tsc_service import get_all_unique_skills, get_mapping_import_summary
   app = create_app()
   with app.app_context():
       skills = get_all_unique_skills()
       summary = get_mapping_import_summary()
       print(f'Skills loaded: {len(skills)}')
       print(f'Import summary: {summary}')
   "
   ```

7. **Activate the new version** via the Admin UI once you are satisfied with the data.

8. New proposals will be stamped with the new CASL version ID. Existing proposals retain their original version stamp.

---

### 8.5 Viewing the CASL Version on a Project

- **Project detail page:** A badge reading the CASL version label appears in the page header and in the Proposal Metadata card. If the version has been archived since the project was generated, an "Archived version" warning is shown.
- **Admin dashboard:** Shows the current active CASL version and a link to manage all versions.

---

### 8.6 Managing Versions via Flask Shell

You can also manage CASL versions programmatically from the Flask shell:

```python
# Start a Flask shell:
#   .\Scripts\python.exe -c "from app import create_app; app = create_app(); ctx = app.app_context(); ctx.push()"

from app import db
from app.models import CaslVersion
from datetime import date

# List all versions
for v in CaslVersion.query.order_by(CaslVersion.effective_date.desc()).all():
    print(v.id, v.label, v.status, v.effective_date)

# Create a new upcoming version
v = CaslVersion(
    label="Skills Framework 2.0 (Jan 2026)",
    status="upcoming",
    effective_date=date(2026, 1, 1),
    source_filename="sf2_jan2026.xlsx",
    notes="Major revision aligned with SkillsFuture 2.0.",
)
db.session.add(v)
db.session.commit()
print(f"Created version id={v.id}")

# Activate a version (archives all current active versions first)
CaslVersion.query.filter_by(status="active").update({"status": "archived"})
v.status = "active"
db.session.commit()
print(f"Activated version: {v.label}")
```

---

## 9. Database Maintenance

### 9.1 Locating the Database File

```
instance/cdw.db
```

This path is relative to the project root. The `instance/` directory is git-ignored and should never be committed. It is created automatically if it does not exist.

---

### 9.2 Taking a Backup

**Simple file copy (sufficient for SQLite):**

```powershell
$timestamp = Get-Date -Format "yyyyMMdd_HHmmss"
Copy-Item "instance\cdw.db" "instance\cdw_backup_$timestamp.db"
Write-Host "Backup saved: instance\cdw_backup_$timestamp.db"
```

**Using SQLite's online backup command** (safe while the server is running):

```powershell
.\Scripts\python.exe -c "
import sqlite3, shutil, os
from datetime import datetime

src = os.path.join('instance', 'cdw.db')
dst = os.path.join('instance', f'cdw_backup_{datetime.now().strftime(\"%Y%m%d_%H%M%S\")}.db')

src_conn = sqlite3.connect(src)
dst_conn = sqlite3.connect(dst)
src_conn.backup(dst_conn)
dst_conn.close()
src_conn.close()
print(f'Backup written to: {dst}')
"
```

> **Recommendation:** Schedule a daily backup using Windows Task Scheduler or a cron job. Rotate backups and keep at least 7 days of history.

---

### 9.3 Restoring a Backup

1. Stop the application server (to avoid write conflicts).
2. Replace the database file:
   ```powershell
   Copy-Item "instance\cdw_backup_20260328_120000.db" "instance\cdw.db" -Force
   ```
3. Restart the application server.

---

### 9.4 Inspecting the Database Directly

Use the SQLite CLI for raw inspection. If `sqlite3` is not on your PATH, use the Python bundled approach:

```powershell
.\Scripts\python.exe -c "
import sqlite3

conn = sqlite3.connect('instance/cdw.db')
conn.row_factory = sqlite3.Row
cur = conn.cursor()

print('=== users ===')
for row in cur.execute('SELECT id, username, email, is_active, is_admin, created_at FROM users ORDER BY id'):
    print(dict(row))

print()
print('=== projects (latest 10) ===')
for row in cur.execute('SELECT id, user_id, name, created_at FROM projects ORDER BY id DESC LIMIT 10'):
    print(dict(row))

conn.close()
"
```

---

### 9.5 Wiping and Reinitialising the Database

> **Warning:** This permanently deletes all user accounts and all project data. Only do this in a development environment or when intentionally resetting the system.

```powershell
# Step 1: Stop the server first

# Step 2: Delete the database file
Remove-Item "instance\cdw.db" -ErrorAction SilentlyContinue

# Step 3: Reinitialise — creates empty tables
.\Scripts\python.exe -c "
from app import create_app, db
app = create_app()
with app.app_context():
    db.create_all()
    print('Database reset. All tables created fresh.')
"

# Step 4: Re-create at least one admin user before starting the server
```

---

## 10. Running the Test Suite

Run the full regression suite before any deployment or after any code or data file change:

```powershell
.\Scripts\python.exe tests/run_all_smoke.py
```

Expected output:

```
============================================================
  Regression Suite — 30 smoke test file(s)
============================================================

  [PASS]  smoke_admin.py                  58 passed, 0 failed
  [PASS]  smoke_ai_handler.py             301 passed, 0 failed
  [PASS]  smoke_auth.py                   17 passed, 0 failed
  [PASS]  smoke_casl_versions.py          45 passed, 0 failed
  [PASS]  smoke_creative_mode.py          61 passed, 0 failed
  [PASS]  smoke_custom_competencies.py    40 passed, 0 failed
  [PASS]  smoke_day_builder.py            56 passed, 0 failed
  [PASS]  smoke_detail_fields.py          61 passed, 0 failed
  [PASS]  smoke_editable_fields.py        81 passed, 0 failed
  [PASS]  smoke_excel_gen.py             225 passed, 0 failed
  [PASS]  smoke_export.py                 63 passed, 0 failed
  [PASS]  smoke_generate.py               47 passed, 0 failed
  [PASS]  smoke_job_roles.py              61 passed, 0 failed
  [PASS]  smoke_lesson_plan.py           142 passed, 0 failed
  [PASS]  smoke_lo_consistency.py         17 passed, 0 failed
  [PASS]  smoke_mapper.py                  89 passed, 0 failed
  [PASS]  smoke_metadata.py               47 passed, 0 failed
  [PASS]  smoke_models.py                 74 passed, 0 failed
  [PASS]  smoke_project_flow.py           68 passed, 0 failed
  [PASS]  smoke_project_list.py           21 passed, 0 failed
  [PASS]  smoke_projects.py               30 passed, 0 failed
  [PASS]  smoke_proposal.py               52 passed, 0 failed
  [PASS]  smoke_route_recommender.py      58 passed, 0 failed
  [PASS]  smoke_routes_tsc.py             79 passed, 0 failed
  [PASS]  smoke_traceability.py           51 passed, 0 failed
  [PASS]  smoke_traceability_gaps.py      51 passed, 0 failed
  [PASS]  smoke_tsc.py                    97 passed, 0 failed
  [PASS]  smoke_unique_skills.py          71 passed, 0 failed
  [PASS]  smoke_validators.py             39 passed, 0 failed
  [PASS]  smoke_wsq_nonwsq.py              76 passed, 0 failed

============================================================
  Backend Tests: 2178/2178 passed, 0 failures  [PASS]
============================================================
```

**Test file reference:**

| File | Tests | What it covers |
|---|---|---|
| `smoke_admin.py` | 58 | Admin panel routes (`/admin/*`): dashboard stats, paginated user list with search, create/edit user form (validation, duplicate checks, admin flag), reset-password (temp password generation), toggle-active (enable/disable), delete user; security rules — non-admin gets 403, admins cannot delete/deactivate/demote themselves. |
| `smoke_ai_handler.py` | 301 | `_bloom_for_level()` direct mapping (all 6 levels + edge cases); `_mock_generate()` output schema, learning unit structure, custom competency unit insertion, empty TSC list; `generate_content()` delegation sanity; `AIGenerationError` class hierarchy; `_parse_tsc_level()` (all resolution paths); `_proficiency_label()` and `_cap_bloom_to_level()` boundary cases; `_normalize_statement()` verb rewriting; `_knowledge_to_lo()` topic conversion including no-double-prefix for knowledge-level verbs (Understand/Remember/Recall/Know); regression tests against real TSCs `ICT-BAS-0053-1.1` (bloom capping), `FSE-IAD-3003-1.1-1` (themed LU grouping and variable unit sizes), `ACC-ACE-3007-1.1` (ability statements starting with knowledge-level verbs classified as K type with correct bloom_level); `_build_user_message()` knowledge_statements inclusion; dynamic LO count scaling with K/A total; **Group 19**: `_build_user_message()` reclassifies knowledge-verb ability statements (`understand`/`remember`/`recall`/`know`) into `knowledge_statements` before sending to the AI (root-cause fix for the 9-instead-of-10 LO bug); **Group 20** (ABCD framework): `_apply_abcd_format()` unit tests — condition prefix (`"Given"`) applied per bloom level, behaviour verb preserved, degree phrase present; per-bloom condition/degree definitions verified for all 6 levels; empty statement passthrough; unknown bloom level graceful fallback; integration tests — all generated LO statements start with `"Given"`, `source_ka_text` preserves original (unformatted) text for both ability and knowledge statements, total LO count matches K/A split; **Group 21** (ABCD boundary cases + exclusions): Evaluate/Create bloom levels produce correct condition and degree strings; behavior verb's first character is genuinely lowercased in the formatted output; seed outcomes (creative mode) and custom competency outcomes are explicitly NOT ABCD-formatted (do not start with `"Given"`); **Group 22** (weak verb replacement + LO quality scoring): `_replace_weak_verb()` unit tests — all four weak verbs (`understand`/`know`/`learn`/`appreciate`) mapped to Bloom-appropriate replacements at representative levels; level-0 fallback; strong verbs (`apply`) left unchanged; capitalisation preserved; empty string returns empty; `_WEAK_VERB_REPLACEMENTS` key coverage + level-0 default per verb; `_score_lo_quality()` unit tests — good LO scores 4/4 (has_condition, has_measurable_verb, avoids_weak_verbs, has_degree all True); bare weak-verb LO flagged (avoids_weak_verbs=False, has_condition=False, score<4); ABCD-formatted LO with weak behavior verb flagged (behavior verb extracted after first comma, avoids_weak_verbs=False, score<4); ABCD-formatted LO with strong verb passes (avoids_weak_verbs=True, score=4); Analyse LO scores 4/4; empty statement returns score=0; `_BANNED_WEAK_VERBS` membership checks (understand/know/learn/appreciate banned; apply not banned); quality integration: 5 generated LOs — `"understand"`/`"know"` absent from all statement behavior clauses after pipeline replacement; all LOs score >=2/4; majority score 4/4; Level-1 replacement verb is Bloom-appropriate (<=Apply); **Group 23** (`_apply_quality_fallback()` unit tests): fallback produces ABCD-compliant 4/4 statement for typical weak-verb scenario (`grasp`); measurable leading verbs preserved as-is — `document`, `apply`, `assess` all used as behavior verb without double-verb phrasing (e.g. no `"apply apply..."` or `"apply document..."`); `understand` stripped and replaced with Bloom-level fallback; all six Bloom levels produce 4/4 output; absent `source_ka_text` falls back to statement; degree phrase always contains `"according to"`; `_FALLBACK_VERBS` and `_FALLBACK_DEGREE` cover all six Bloom levels; **Group 24** (updated ABCD phrases + `grasp` split-behavior): `_apply_abcd_format()` output for all 6 bloom levels scores 4/4 via `_score_lo_quality()` (end-to-end verification with stronger condition/degree phrases from PRs #70/#72); new condition substring checks — Remember `"job aids"`, Apply `"practical"`, Analyse `"relevant data"`, Evaluate `"supporting evidence"`, Create `"constraints"`; new degree substring checks — Remember `"without omission"`, Understand `"according to the provided framework"`, Apply `"and procedures"`, Analyse `"based on defined evaluation criteria"`, Evaluate `"justified reasoning"`, Create `"within organisational guidelines"`; `"grasp"` split-behavior: confirmed in `_BANNED_WEAK_VERBS` (quality scorer flags avoids_weak_verbs=False) but NOT in `_WEAK_VERB_REPLACEMENTS` (pipeline does not auto-replace; `_replace_weak_verb()` returns text unchanged); **Tests 8-11** (ACC-ACE-3007-1.1 regression): `ability_statements` count == 4 and `knowledge_statements` count == 6; historically-dropped items present (`Organisation's mission, vision and values` and `Features of systems thinking`); all 10 expected K/A substrings verified in `source_ka_text`; downstream `generate_content()` produces exactly 10 curriculum rows and 10 day_plan rows. |
| `smoke_auth.py` | 17 | Login, logout, session, inactive account, redirect-to-next. |
| `smoke_casl_versions.py` | 45 | `CaslVersion` model CRUD and status transitions (active/inactive/archived); `get_active_casl_version()` / `get_active_casl_version_id()` helpers; `get_casl_version_for_date()` effective-date lookup; `Project.casl_version_id` FK stamping at generation; no silent overwrite — creating a new version does not remove old ones; multiple CASL versions coexist in the database. |
| `smoke_creative_mode.py` | 61 | Creative Mode workflow: `suggest_tscs_for_outcomes()` keyword-match scoring and edge cases; `Project.workflow_mode` and `seed_learning_outcomes` model column round-trips; `generate_content()` and `build_proposal()` with `seed_outcomes` parameter (AI and mock modes); step indicator mode-aware labels (`"Define Outcomes"` vs `"Select Competencies"`); `GET /generate/creative` and `POST /generate/creative` routes; `POST /generate/suggest-tscs` JSON API. |
| `smoke_custom_competencies.py` | 40 | Custom competency validators (`sanitize_text`, `validate_custom_competencies`, `validate_competency_input`); `POST /tsc/custom` route (add/remove/clear, max-10 cap, unauthenticated 302); `Project.custom_competencies` model round-trip; mock AI generation with custom competencies (Provider-Defined LU); mapper `[Provider-Defined]` prefix in `unique_skills`; CASL threshold counting with provider-defined skills; Non-WSQ custom-only generate route; WSQ rejection of custom competencies. |
| `smoke_day_builder.py` | 56 | Day Builder (Non-WSQ day-plan editor): `_flatten_day_plan()` normalisation (nested→flat format, topic fallback to day title, flat legacy passthrough); `write_nonwsq_day_plan()` end-to-end with nested input; Day Builder card present on Non-WSQ detail page (and absent for WSQ); edit/save/cancel workflow; day plan data persistence across page reload; validation (day number < 1 filtered, duration clamped to 0–1440, title truncated to 200 chars); day plan survives Mark as Reviewed (persisted in both `generated_structure` and `edited_content`); detail page prefers `edited_content` over `generated_structure`; auto-save interception markup (`autoSaveDayPlan`, `isDirty`, `beforeunload` handler, review-form pre-submit save, export-link pre-navigate save). |
| `smoke_detail_fields.py` | 61 | Project detail page new content sections: Course Overview card (`about`, `learning_points`), Course Background card (`background`, `target_audience`, `prerequisites`, `entry_requirements`), K/A classified numbered badges on each curriculum row (`K1`, `K2`… for Knowledge statements; `A1`, `A2`… for Ability statements — all K rows rendered before all A rows), Instructional Design (curriculum) table (`id="curriculum-table"`, `id="curriculum-count-badge"` with singular/plural “N item(s)” text, per-row delete button with `cur-delete-btn` class), Methodologies table; **Group 7** (quality gate badge): `Q{n}/4` badge renders on each LO row in the learning units card when `quality_score` is present; `Q3/4` badge present for score-3 LO; `Q4/4` badge present for score-4 LO; `LO quality: 3/4` and `LO quality: 4/4` tooltip text rendered; badge absent when project has no quality scores. |
| `smoke_editable_fields.py` | 81 | In-place proposal editing via `POST /projects/<id>/edit`: Course Overview fields (`about`, `learning_points`), Course Background fields (`background`, `target_audience`, `prerequisites`, `entry_requirements`), Curriculum / K&A statements, Methodologies, combined payload; template renders edit-field elements for all editable sections; `data-original` attributes present for cancel support. |
| `smoke_excel_gen.py` | 225 | Excel generation for both WSQ (LU/LO grid) and Non-WSQ (day-plan layout); `write_section_3` K-rows-first grouping (all Knowledge statement rows written before all Ability statement rows); `write_section_2` (Background tab, B4/B8; J4/J8 for CCS); `write_section_4` (Declarations tab — "We agree." written to column E rows 6, 10–13, 15 for all courses, E16 for CCS courses only); `write_section_1` C2 (RTP name), C5 (CASL/CEB-endorsed programme subtype), C8 (skill count auto-computed), C9 (CCS Yes/No auto-detected); `_count_skills`, `_detect_ccs`, `_safe_int`, `_compute_total_duration`, `_build_module_list`, `_write_total_duration`, `_write_module_list`; `_write_methodologies` rationale auto-generation (instructional H-col and assessment O-col); `write_nonwsq_day_plan()` direct tests (including nested Day Builder format via `_flatten_day_plan`); MergedCell-safe write; dispatch logic via `is_wsq_type()`; end-to-end `generate_excel()` with all enhancements; `write_section_3` B4 LU sequencing rationale (WSQ written, Non-WSQ skipped); Non-WSQ vs WSQ assessment vocabulary separation; AI mock `lu_sequencing_rationale`, `ccs_thematic_focus`, `ccs_experiential_learning` output fields; mapper pass-through of all three new fields; **Test 21b** `_write_methodologies` Non-WSQ day-plan path: integer day numbers in column B (not LU strings), per-day duration summed, blank assessment fields (J/K/L/M/N/O columns) for non-assessed days, assessed days carry the correct mode and LO reference, rationale auto-generated; **Test 21c** `_parse_day_number` unit tests (int passthrough, `"Day N"` string parsing, numeric string, `None` fallback, no-digit and multi-digit-sequence edge cases); `_flatten_day_plan` normalises legacy `"Day N"` string day values to integers; end-to-end `_write_methodologies` with legacy string day keys; WSQ curriculum fallback behaviour preserved; Non-WSQ with empty `day_plan` falls through to curriculum path (else-branch); curriculum fallback for Non-WSQ populates assessment columns correctly; **Test 22** (supplementary workbook): `_extract_unit_number()` unit tests (int passthrough, `"LU1"`/`"LU 2"`/`"Day 3"`/`"1"`/`"LO2.1"` parsing, `None`/empty/no-digit returns `None`); `generate_supplementary_excel()` with real tsc_mappings (ICT-DIT-4010-1.1, 2 LOs, methodology with duration=60) — all 3 sheet names present, cross-ref row data + tick mark verified, assessment plan LO data + mode/duration from methodology, lesson plan WSQ LU and LO description; `write_lesson_plan_summary()` upgraded to Gagne-format sheet: section-header rows (INTRODUCTION / BODY / CLOSING / TRANSFER), LO-header rows (one per LO), and event rows; Introduction row 2 is the section header; row 3 col 2 carries `"Event 1: Gain Attention"`; row 3 duration is a positive integer; row 3 instructions are non-empty; Body section header appears in rows 2-30; LO description text (`"core analytics"`) appears somewhere in the sheet; empty-`tsc_mappings` path writes a single informational `"No lesson plan generated"` row; `tsc_mappings`-present path writes Introduction and Body section headers. |
| `smoke_export.py` | 63 | Export route authentication, response codes, CEB endorsement gate (missing evidence blocks download), Tier 2 CASL threshold gate (low coverage blocks download), SSG logo and image preservation across all template sheets (`READ BEFORE FILLING`, `Annex A`, `Annex B`, `Annex C`); `_build_course_data` includes `ccs_codes` set; **Tests 11-14** (supplementary workbook route): unauthenticated POST redirects, wrong-user 403, authenticated download returns 200 xlsx with `_supplementary.xlsx` filename and PK magic bytes with all 3 sheet names present, `has_tsc_mappings=False` hides download button and shows info note; **Tests 15-16**: POST to nonexistent project returns 404, project with `tsc_mappings` shows supplementary download button on export page and renders `#cross-ref-card`/`#cross-ref-table` on detail page; **Test 17**: `#assessment-plan-card`/`#assessment-plan-table` present on detail page when `tsc_mappings` exist, LO ID, Bloom level, assessment mode and duration from methodology rendered; **Test 18**: `#lesson-plan-card`/`#lesson-plan-table` always present on detail page; Non-WSQ project with `tsc_mappings` renders Gagne-format lesson plan (`INTRODUCTION` section header present); `#lesson-plan-card` present for WSQ curriculum project; WSQ LU and LO description appear elsewhere on the detail page. |
| `smoke_generate.py` | 47 | `course_type` propagation from session into `project.content` and `project.course_type` model column; `project.unique_skills` list for Non-WSQ CASL vs empty list for WSQ; fallback to `DEFAULT_COURSE_TYPE`; `funding_intent` selector rendered for Non-WSQ types; Tier 1/Tier 2 saved to `project.funding_intent` with `tier2_route` populated when CASL coverage data is present. |
| `smoke_lesson_plan.py` | 142 | `build_gagne_lesson_plan()` Gagne's Nine Events lesson plan builder: `_bloom_bucket()` normalisation (Remember/Understand → knowledge, Apply → apply, Analyse/analyze → analyse, Evaluate → evaluate, Create → create, unknown → apply default); `_select_methods()` per Bloom's bucket (knowledge: lecture/questioning; apply: demonstration/guided practice; analyse: case analysis/discussion; evaluate: peer review; create: project work); `_select_resources()` per Bloom's bucket + assessment type; empty input: `[]` and no-LO tsc_mappings both return `[]`; output structure with 3 LOs — section headers for Introduction/Body/Closing, 3 LO-header rows (one per LO), at least 9 event rows, events 1-9 all represented; Introduction section (Events 1-3): 3 event rows, Event 1 name is `"Gain Attention"`, instructions non-empty, course title embedded in Event 1 text, duration > 0, methods/resources non-empty; Event 2 name is `"Inform Learners of Objectives"`; Event 3 name verified; Body section (Events 4-7 per LO): 12 body event rows (3 LOs × 4 events), LO1.1 carries events 4-7, Event 4 instructions mention LO description text, Apply-level LO methods contain demonstration/practice/case; Closing / Transfer section (Events 8-9): 2 closing event rows, Event 8 name is `"Assess Performance"`, Event 8 mentions assessment modes from LOs, Event 9 name is `"Enhance Retention & Transfer"`, instructions non-empty; all event rows have required fields (event_name, positive-integer duration, non-empty instructions/methods/resources). |
| `smoke_lo_consistency.py` | 17 | LO ID consistency regression for ACC-AUD-4006-1.1: canonical `lo_id` (`LO1`, `LO2`, …) is identical across all proposal sections (Learning Units, Curriculum, Day Plan, TSC Traceability Mapping); expected count of exactly 8 LOs; all canonical lo_ids are unique; no section independently renumbers LOs differently. |
| `smoke_job_roles.py` | 61 | Job Role service API (no-data graceful returns, `_find_column` helper, mock-data inject/search/lookup); route tests for `GET /tsc/job-roles` (200, JSON shape, unauthenticated 302, no-match search), `GET /tsc/job-roles/tscs` (missing title 400, unknown title 400, valid title 200 with `title`/`tsc_codes`/`count`), and `GET /tsc/` rendering the job role card when roles are loaded. |
| `smoke_mapper.py` | 89 | TSC-to-proposal field mapping rules; new rich-content fields (`about`, `learning_points`, `background`, `target_audience`, `prerequisites`, `entry_requirements`, `methodologies`) passed through from ai_output; missing fields default to empty string/list; day plan outcome objects carry `k` (Knowledge statement) and `a` (Ability statement) fields derived from the Bloom's level (`remember`/`understand` → K; all other levels → A); global LO numbering — `lo` labels (`LO1`, `LO2`, `LO3`…) are sequential across all learning units, never reset to `LO1` at the start of a new unit; **Test 11** (K/A Statement `source_ka_text` preservation): `_build_curriculum()` `k`/`a` field uses original `source_ka_text` (not ABCD-formatted LO) when present; `lo_desc` retains the full ABCD statement; `k`/`a` field does not start with `"Given"`; absent `source_ka_text` falls back to the LO statement; **Test 12** (ACC-ACE-3007-1.1 downstream count consistency): `generate_content([ACC-ACE-3007-1.1 TSC], course_type="Non-WSQ CASL")` produces exactly 10 LOs; `build_proposal()` curriculum row count == 10; day_plan row count == 10; all 10 expected K/A substrings present in curriculum `k`/`a` fields (regression guard for the historically-dropped items). |
| `smoke_metadata.py` | 47 | Generate → Review metadata persistence; project detail page: Proposal Metadata card rendering (project name, course type badge, funding intent badge, legacy project omission); `POST /projects/<id>/edit` for `project_name` and `funding_intent` (validation: blank name ignored, long name ignored, invalid tier ignored, Tier 2 detail preservation on re-edit); edit rejected with 400 when project step is not `generated`/`completed`; metadata survives page reload. |
| `smoke_models.py` | 74 | Database schema (all columns including `course_type`, `selected_unique_skills`, `funding_intent`, `endorsement_evidence`); ORM round-trips; `to_dict` keys; corrupt JSON fallbacks. |
| `smoke_project_flow.py` | 68 | Full project lifecycle: draft → generate → review → complete; `POST /projects/<id>/regenerate` restores TSC codes and course_type to session and redirects to /generate/ (ownership + 404 checks); `POST /projects/<id>/edit` JSON endpoint saves in-place edits to `generated_structure` and `edited_content` (course_title, assessment_strategy, duration_hours, learning_unit titles, learning_outcome statements; 400 non-JSON, 403 wrong user, 404 nonexistent); `GET /projects/<id>/ka_coverage_matrix` JSON endpoint (shape, LO count, tsc_code/lo_id/statement/bloom_level/source_ka_type keys, ownership + 404 checks). |
| `smoke_project_list.py` | 21 | Project list route: ownership isolation, sort order, status badges. |
| `smoke_projects.py` | 30 | `_resolve_tscs()` helper (valid codes, unknowns, mixed, empty); `_workflow_step_number()` all step-name-to-int mappings; security headers (X-Frame-Options, X-Content-Type-Options, Referrer-Policy, CSP) on every response; custom 403/404 error pages (correct status code + expected body text); rate limiting (POST /auth/login returns 429 within 11 attempts). |
| `smoke_proposal.py` | 52 | `build_proposal()` for all course types; Non-WSQ CASL `unique_skills` key and `_casl_coverage` advisory; WSQ proposal does not include these keys. |
| `smoke_routes_tsc.py` | 80 | Four active course-type buttons + Non-WSQ CEB-endorsed legacy type (`POST /tsc/course-type`), invalid type fallback, WSQ 2.0 status notice, CEB endorsement guidance, CASL/Emerging columns rendered for Non-WSQ (and absent for other types), CASL/Emerging filter params (`?casl=1`, `?emerging=1`) active state, hidden inputs, filter badge, and filter buttons absent for WSQ types. |
| `smoke_route_recommender.py` | 58 | `recommend_course_route()` priority cascade (WSQ 2.0 > CEB-endorsed > Non-WSQ CASL > Needs review); CASL threshold gate (≥50% unique skills must be CASL-tagged for WSQ 2.0 or Non-WSQ CASL recommendation); WSQ inference from course type; CEB-endorsed path; return structure keys (`recommended_route`, `confidence`, `criteria_met`, `criteria_not_met`, `explanation_for_user`, `warnings`, `casl_coverage`, `casl_count`, `casl_total`); edge cases (empty skills, missing context fields). |
| `smoke_traceability.py` | 51 | `build_tsc_mappings()` output shape, LO grouping by TSC code, LO entry fields (`lo_id`, `description`, `bloom_level`, `unit`, `assessment`), unique LO IDs, assessment derivation by Bloom's level, empty-input handling, round-robin fallback for unassigned LOs, `CUSTOM` tsc_code skipping, `validate_tsc_mappings()` (valid/empty/no-LOs/duplicates), assessment strategy keyword variants (project, quiz/MCQ), mapper integration (`tsc_mappings` key present in proposal dict), `Project.tsc_mappings` model round-trip, single-TSC multi-unit, empty statement skipping; `source_ka_type` and `source_ka_text` fields present on LO entries and round-tripped through mapper. |
| `smoke_traceability_gaps.py` | 51 | `validate_tsc_mappings()` enhanced error messages (TSC code+title in errors, missing LO description/assessment, all issues reported in one pass, duplicate LO IDs across TSCs); WSQ export gate (blocked when traceability invalid, passes when valid, Non-WSQ not blocked); `generate_excel()` integration — asserts that the TSC Traceability Matrix sheet is **not** present in the output (strict SSG template adherence: the sheet is no longer appended at export time). |
| `smoke_tsc.py` | 97 | TSC data loading, TSC/CCS API shape checks, Unique Skills API (data loaded from files), `get_tsc_casl_map()` return type/idempotency/CASL flag coverage, `get_tsc_emerging_map()` return type/idempotency/emerging flag coverage; **Test Group 12** (ACC-ACE-3007-1.1 source K/A count regression): ability count == 4, knowledge count == 6, total == 10; historically-dropped items present (`"Organisation's mission, vision and values"`, `"Features of systems thinking"`); all 10 K/A substrings verified in TSC source data; no NaN in TSC dict. |
| `smoke_unique_skills.py` | 71 | Unique Skills catalogue API (G1–G3), CCS support (G6), CASL threshold validation (G2), CEB endorsement validation (G7), Non-WSQ duration sum check (G5). |
| `smoke_validators.py` | 39 | WSQ and Non-WSQ validator rules (assessment modes, MCQ supplementary-only, K&A completeness, break limits, programme type). |
| `smoke_wsq_nonwsq.py` | 76 | End-to-end WSQ and Non-WSQ proposal structure; day-plan vs curriculum branch; course type dispatch; **Group 5** extended: `_build_day_plan()` outcome rows carry `k` and `a` fields using `source_ka_text` (not ABCD-formatted LO) — `remember`/`understand` bloom -> K field; all other levels -> A field; absent `source_ka_text` falls back to LO statement; `validate_wsq_ka_coverage()` (all K&A items accounted for in traceability mappings, missing items reported, Non-WSQ skipped, empty proposals handled). |

**Do not deploy if any test fails or if warnings appear.**

---

## 11. Logs and Diagnostics

CDW writes structured log output to a **rotating log file** at `instance/logs/cdw.log`. A new log file is started when the active file reaches 5 MB; up to 5 backups are kept. Logging is suppressed during test runs (`app.testing = True`).

Log entries use the format:
```
YYYY-MM-DD HH:MM:SS LEVEL logger—message
```

**View recent log entries:**

```powershell
Get-Content instance\logs\cdw.log -Tail 50
```

**Watch live (tail -f equivalent):**

```powershell
Get-Content instance\logs\cdw.log -Wait -Tail 20
```

**Key log identifiers:**

| Logger name | Module | What it logs |
|---|---|---|
| `app.services.tsc_service` | tsc_service.py | TSC/CCS file load status, Unique Skills load status, missing file errors, row counts |
| `app.services.excel_gen` | excel_gen.py | Formula cell skip warnings, MergedCell skip warnings, vocabulary warnings, row limit warnings |
| `app.routes.tsc` | tsc.py | Course type changes, draft project sync failures |
| `app.routes.generate` | generate.py | Display-only TSC resolution; project save confirmation |
| `app.routes.projects` | projects.py | Project resume, review, and delete events |
| `app.services.proposal_service` | proposal_service.py | AI generation success/failure, fallback to rule-based, unknown TSC code warnings, WSQ soft-validation warnings, Non-WSQ CASL unique-skills advisory |
| `app.services.mapper` | mapper.py | TSC traceability validation warnings (advisory — generation is not blocked when `validate_tsc_mappings` raises) |

**View startup logs** (check TSC file loaded correctly):

```powershell
.\Scripts\python.exe run.py 2>&1 | Select-String "TSC|ERROR|WARNING"
```

**Enable verbose debug logging:**

```powershell
$env:APP_ENV = "development"
.\Scripts\python.exe run.py
```

**What to look for:**

| Log message | Meaning | Action |
|---|---|---|
| `Loading TSC data from '...'` | Normal startup | None |
| `Loading Job Role→TSC mapping from '...'` | Normal startup | None |
| `Job Role data loaded: N roles with valid TSC mappings.` | Job Role data loaded successfully | None |
| `Sheet 'Job Role_TCS_CCS' not found in '...'` | Job Role sheets absent from the Excel file | Obtain the correct dataset version; job role suggestion will be unavailable until the file is replaced. |
| `TSC Excel file not found at '...'` | TSC/CCS data file missing | Place the file at the expected path |
| `Loading Unique Skills from '...'` | Normal startup | None |
| `Unique Skills loaded: N entries.` | Unique Skills data loaded successfully | None |
| `Unique Skills file not found at '...'` | Unique Skills list missing | Obtain the file and place it at `data/jobsandskills-skillsfuture-unique-skills-list.xlsx`. Non-WSQ CASL advisory will be skipped. |
| `Loading TSC-to-Unique-Skills mapping from '...'` | Normal startup | None |
| `TSC-to-Unique mapping loaded: N TSC codes mapped.` | Mapping data loaded successfully | None |
| `safe_cell_write: skipped ... contains formula` | Template cell is a formula — not a bug | None (expected behaviour — formula cells are preserved) |
| `safe_cell_write: skipped ... MergedCell (read-only)` | Target cell is inside a merged range and is not the top-left cell — not a bug | None (expected behaviour for Sheet `2 - Background` cells) |
| `Unrecognised assessment mode '...'` | Data passed to export contained an unrecognised vocabulary value | Review the course data being sent to the export service |
| `TSC code not found in catalogue: ...` | TSC code not found during proposal pipeline | Normal — reported in `missing_codes`; generation proceeds from resolved codes |
| `AI generation succeeded for N TSCs` | OpenAI call completed successfully | None |
| `AI generation failed, falling back to rule-based: ...` | OpenAI call failed (auth, rate limit, parse error, etc.) | No action needed — rule-based fallback was used. Investigate if this persists. |
| `WSQ validation warning: ...` | Proposal was saved but violated a WSQ constraint (e.g. fewer than 2 distinct assessment modes, MCQ used without supplementary modes, or an LO with no K or A statement) | Review the generated curriculum in the project detail page — the proposal is saved but may need manual correction before submission. |

---

## 12. Security Hardening Checklist

Complete this checklist before exposing the application to any network beyond localhost.

| Item | Status | Action |
|---|---|---|
| `SECRET_KEY` is a random 32+ byte hex string | [ ] | `..\Scripts\python.exe -c "import secrets; print(secrets.token_hex(32))"` → set in `.env` |
| `.env` file is not committed to git | [ ] | Confirm `.env` is in `.gitignore` |
| `DEBUG = False` in production | [ ] | Set `APP_ENV=production` before launching (`run.py` reads this env var) |
| CSRF protection enabled | [x] | Flask-WTF `CSRFProtect` initialised in `app/__init__.py`; token injected via `base.html` |
| Login rate limiting enabled | [x] | Flask-Limiter enforces 10 POST requests/minute per IP on `POST /auth/login` |
| Security headers set | [x] | `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Content-Security-Policy` added via `@app.after_request` |
| Session timeout configured | [x] | `PERMANENT_SESSION_LIFETIME = 8 hours` in `Config` base class |
| Audit log enabled | [x] | Rotating file log at `instance/logs/cdw.log` (5 MB × 5 backups) |
| HTTPS enforced | [ ] | Put the app behind a reverse proxy (nginx/Caddy) with a TLS certificate |
| `instance/cdw.db` is not web-accessible | [ ] | Confirm your web server does not serve the `instance/` directory |
| Data files are not web-accessible | [ ] | Confirm your web server does not serve the `data/` directory |
| Default admin password changed | [ ] | Use a strong unique password for every account |
| Regular database backups scheduled | [ ] | Set up daily automated backups (see Section 9.2) |
| Dependencies are up to date | [ ] | `pip list --outdated` — update and re-test regularly |

---

## 13. Upgrading the Application

```powershell
# Step 1: Back up the database
$ts = Get-Date -Format "yyyyMMdd_HHmmss"
Copy-Item "instance\cdw.db" "instance\cdw_pre_upgrade_$ts.db"

# Step 2: Pull latest code
git pull origin main

# Step 3: Install any new dependencies
.\Scripts\python.exe -m pip install -r requirements.txt

# Step 4: Run the test suite — must be 100% pass before proceeding
.\Scripts\python.exe tests/run_all_smoke.py

# Step 5: The database schema is updated automatically on next startup
#         (db.create_all() adds new tables but does not modify existing ones)
#         For column/schema changes, manual migration steps will be documented
#         in the relevant release notes.

# Step 6: Restart the server
python run.py   # development
# or restart the systemd service for production:
# sudo systemctl restart cdw
```

> **Schema migrations:** CDW currently uses `db.create_all()` which only adds new tables. If a release changes existing table columns, a manual migration script will be provided with that release. Always read the release notes before upgrading.

---

## 14. Troubleshooting

### Application fails to start — `ImportError` or `ModuleNotFoundError`

The virtual environment is not active or dependencies are not installed.

```powershell
.\Scripts\python.exe -c "import flask; print(flask.__version__)"
# If this fails: .\Scripts\python.exe -m pip install -r requirements.txt
```

---

### Application starts but TSC Browser shows no entries

The TSC data file is missing or the sheet name is wrong.

```powershell
Test-Path "data\jobsandskills-skillsfuture-skills-framework-dataset.xlsx"
# If False: place the file at that path and restart

.\Scripts\python.exe -c "
import openpyxl
wb = openpyxl.load_workbook('data/jobsandskills-skillsfuture-skills-framework-dataset.xlsx', read_only=True)
print('Sheets:', wb.sheetnames)
"
# Confirm 'TSC_CCS_K&A' is in the list
```

---

### `sqlite3.OperationalError: no such table: users`

The database has not been initialised.

```powershell
.\Scripts\python.exe -c "
from app import create_app, db
app = create_app()
with app.app_context():
    db.create_all()
    print('Tables created.')
"
```

---

### User cannot log in — credentials are correct

1. Confirm the account exists and `is_active` is `True`:
   ```powershell
   .\Scripts\python.exe -c "
   from app import create_app
   from app.models import User
   app = create_app()
   with app.app_context():
       u = User.query.filter_by(username='alice').first()
       print(u, 'active:', u.is_active if u else 'N/A')
   "
   ```
2. If `is_active` is `False`, re-enable the account (see [Section 4.6](#46-re-enable-a-user-account)).
3. If the account looks correct but login still fails, reset the password (see [Section 4.4](#44-reset-a-users-password)).

---

### `SECRET_KEY` was changed — all users logged out

This is expected behaviour. Changing `SECRET_KEY` invalidates all signed session cookies. Users simply need to log in again. No data is lost.

---

### Excel export downloads an empty or corrupt file

1. Confirm the template exists:
   ```powershell
   Test-Path "data\course_proposal_form_22dec2025.xlsx"
   ```
2. Run the excel_gen smoke tests:
   ```powershell
   .\Scripts\python.exe tests/smoke_excel_gen.py
   ```
3. Check the server logs for `safe_cell_write` warnings or `openpyxl` errors.

---

### `UNIQUE constraint failed: users.username` when creating a user

A user with that username already exists. Use [Section 4.3](#43-list-all-users) to list existing users before creating new ones.

---

### AI generation falls back to rule-based output every time

1. Confirm `OPENAI_API_KEY` is set in `.env`:
   ```powershell
   Get-Content .env | Select-String "OPENAI"
   ```
2. Check server logs for the exact failure message (e.g. `AuthenticationError`, `RateLimitError`).
3. Verify the API key is valid by testing it directly:
   ```powershell
   .\Scripts\python.exe -c "
   import os; os.environ['OPENAI_API_KEY'] = 'sk-...'  # paste your key
   import openai
   client = openai.OpenAI()
   r = client.models.list()
   print([m.id for m in r.data[:3]])
   "
   ```
4. If the key is correct but generation still fails, the rule-based fallback produces valid output — this is expected behaviour, not an error.

---

### `ModuleNotFoundError: No module named 'openai'`

The `openai` package was not installed. Run:

```powershell
.\Scripts\python.exe -m pip install -r requirements.txt
```

AI generation will fall back to rule-based until the package is installed.

---

### `instance/` directory does not exist

```powershell
New-Item -ItemType Directory -Path "instance" -Force
```

The app will create `cdw.db` inside it on first startup.
