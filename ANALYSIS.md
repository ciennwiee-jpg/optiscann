# OptiScan Website — Code Analysis

_Last updated: 2026-07-29_

## Table of Contents

1. [Overview](#1-overview)
2. [Backend (`app.py`)](#2-backend-apppy)
3. [Frontend](#3-frontend)
4. [Data Files](#4-data-files)
5. [Findings](#5-findings)
   - [5.1 Security (high priority)](#51-security-high-priority)
   - [5.2 Data & Architecture](#52-data--architecture)
6. [Suggested Next Steps](#6-suggested-next-steps-not-yet-implemented)
7. [Sample Fix Snippets](#7-sample-fix-snippets)
8. [Planned Feature: Migrate to PostgreSQL](#8-planned-feature-migrate-usersjson--pendingjson-to-local-postgresql)
9. [Recommendation: Split `dashboard.html`](#9-recommendation-split-dashboardhtml-into-smaller-files-plain-htmlcssjs-no-build-step)

## Version History

_This document keeps a single stable filename; changes are tracked here instead of in the filename._

| Version | Date | Summary |
|---------|------|---------|
| 1.0 | 2026-07-28 | Initial analysis: overview, backend/frontend breakdown, findings, next steps, fix snippets (7.1–7.7), planned PostgreSQL migration (8.1–8.2, 8.4), `dashboard.html` split recommendation (section 9) |
| 1.1 | 2026-07-29 | Added CSRF/HTTPS fix (7.8), future schema-expansion ideas (8.3), cross-references between findings/checklist/snippets, table of contents, quick-reference findings table, glossary of terms, clarifying note in 7.3 |

## 1. Overview

**OptiScan** is a lightweight prototype web app for eye-condition screening/telehealth, supporting three roles: **patient**, **medical professional**, and **admin**.

```
Website/
  app.py          — Python stdlib HTTP server (no framework), serves static files + tiny JSON API
  OptiScan.html   — Login/Signup portal (client-side auth logic, admin password embedded)
  dashboard.html  — Large single-page app: scanner, chat, patient dashboard, profile, settings, admin panel
  style.css       — Shared dark/maroon theme
  data/
    users.json    — Registered users (currently empty array)
    pending.json  — Pending medical-professional approvals (currently empty array)
```

## 2. Backend (`app.py`)

- Uses `ThreadingHTTPServer` + `BaseHTTPRequestHandler` (Python standard library only, no Flask/Django).
- Routes:
  - `GET /`, `/dashboard`, `/dashboard.html`, `/style.css` → static file serving
  - `GET /api/health` → health check JSON
  - `GET /api/accounts` → returns all users + pending registrations
  - `POST /api/register` → registers a new user (or queues medical professionals for approval)
  - `POST /api/login` → authenticates a user
- Data is persisted as flat JSON files (`users.json`, `pending.json`) under `data/`, read/written on every request (no locking, no DB).

## 3. Frontend

- No build step or framework — plain HTML/CSS/JS.
- [OptiScan.html](Website/OptiScan.html): combined login/signup form. Toggles between Sign Up / Log In / Guest access views. Talks to `/api/register` and `/api/login`, with a `localStorage`-based fallback (`optiScanUsers`) if the backend call fails — meaning the app can also run fully client-side.
- [dashboard.html](Website/dashboard.html): a very large single-page app containing all tabs in one file:
  - **Homepage** — welcome banner, doctor directory, proponents list
  - **Scanner** — camera capture UI + placeholder "AI Eye Assessment" (no real model, just UI/status text)
  - **Information** — static info cards (myopia, hyperopia, astigmatism, cataracts)
  - **Chats** — patient/professional messaging UI backed by `localStorage` (`optiScanMasterChats`)
  - **Patient Dashboard** ("care" tab, professionals only) — patient list, profile, care chat thread
  - **Profile** — editable profile fields, doctor-specific fields shown conditionally
  - **Settings** — font size / theme preference (`localStorage`)
  - **Admin Panel** — medical verification queue, active account directory
- Role/session state is derived from the URL query string (`?role=...&name=...`) and a `localStorage` item `optiScanCurrentUser` — no server-side session or token.

## 4. Data Files

- `data/users.json` — currently `[]`
- `data/pending.json` — currently `[]`
- Both are read/written directly as plaintext JSON with no encryption.

## 5. Findings

Quick reference — finding, severity, and where the fix lives:

| # | Finding | Severity | Fix |
|---|---------|----------|-----|
| 1 | Hardcoded admin password | High | [7.1](#71-remove-the-hardcoded-admin-backdoor) |
| 2 | Plaintext password storage | High | [7.2](#72-hash-passwords-instead-of-storing-plaintext) |
| 3 | No server-side session/authorization (`/api/accounts` leak) | **Critical** | [7.3](#73-use-server-side-sessions-instead-of-trusting-the-client), [7.7](#77-critical-enforce-real-server-side-authorization-for-role-gated-ui-and-data) |
| 4 | Unescaped HTML injection (XSS) | High | [7.4](#74-escape-dynamic-values-before-inserting-into-innerhtml) |
| 5 | No CSRF protection / no HTTPS | High | [7.8](#78-add-csrf-protection-and-enforce-https) |
| 6 | Fragile path-safety check | Medium | [7.5](#75-fix-the-static-file-path-safety-check) |
| 7 | Unbounded base64 license images | Medium | [7.6](#76-validate-uploaded-license-images) |
| 8 | Dual source of truth | Medium | [Section 8](#8-planned-feature-migrate-usersjson--pendingjson-to-local-postgresql) |
| 9 | No `.gitignore` separation | Low | — (trivial, no snippet) |
| 10 | Single-file monolith | Medium | [Section 9](#9-recommendation-split-dashboardhtml-into-smaller-files-plain-htmlcssjs-no-build-step) |
| 11 | No tests/CI | Low | — (no snippet) |

### 5.1 Security (high priority)

1. **Hardcoded admin password** (`admin.0ptisc@n0608`) is embedded in plaintext in both `app.py` (server) and `OptiScan.html` (client-side JS) — visible to anyone viewing page source. It also acts as a "magic password" that silently grants the admin role on any registration/login attempt. → **Fix: see [7.1](#71-remove-the-hardcoded-admin-backdoor)**
2. **Plaintext password storage** — passwords are stored unhashed in `users.json`, `pending.json`, and `localStorage`. No use of bcrypt/argon2/PBKDF2 or any salt. → **Fix: see [7.2](#72-hash-passwords-instead-of-storing-plaintext)**
3. **[CRITICAL] No server-side session or authorization — role is client-controlled and `/api/accounts` leaks all data unauthenticated.** → **Fix: see [7.3](#73-use-server-side-sessions-instead-of-trusting-the-client) and [7.7](#77-critical-enforce-real-server-side-authorization-for-role-gated-ui-and-data)**. Role/identity is derived purely from the URL query string and `localStorage` in `dashboard.html`:
   ```javascript
   currentRole = params.get('role') || (storedUser && storedUser.role) || 'patient';
   isAdminMode = (currentRole === 'admin');
   ```
   Visiting `dashboard.html?role=admin&name=Anyone` unhides the Admin Panel tab (`adminTabBtn.hidden = false`) and the Patient Dashboard tab for professionals — pure client-side attribute toggling, not a real access boundary. Worse, the backend endpoint the admin panel calls has **no authorization check at all**:
   ```python
   def handle_accounts(self) -> None:
       users = load_json(USERS_FILE, [])
       pending = load_json(PENDING_FILE, [])
       self.send_json({"ok": True, "users": users, "pending": pending})
   ```
   `GET /api/accounts` returns every registered user and pending professional — including **plaintext passwords** and base64 license images — to *anyone* who calls it, e.g. `curl http://host/api/accounts`, with no login and no role check whatsoever. Additionally, `handle_login` echoes the full stored user record (including the password field) back to the client on every successful login.
4. **Unescaped HTML injection (XSS) risk** — values such as doctor `name`/`qualifications` are inserted into `innerHTML` via template literals without sanitization, so a malicious registration value could inject a script. → **Fix: see [7.4](#74-escape-dynamic-values-before-inserting-into-innerhtml)**
5. **No CSRF protection and no HTTPS enforcement** on `POST /api/register` / `POST /api/login`. → **Fix: see [7.8](#78-add-csrf-protection-and-enforce-https)**
6. **Fragile path-safety check** in `serve_static_file`:
   ```python
   if not target.is_file() or BASE_DIR not in target.parents and target != BASE_DIR:
   ```
   Due to Python operator precedence (`and` binds tighter than `or`), this actually evaluates as `not target.is_file() or (BASE_DIR not in target.parents and target != BASE_DIR)`. Not currently exploitable (only 3 fixed filenames are ever passed in), but fragile if the route table is extended to accept a user-supplied filename. → **Fix: see [7.5](#75-fix-the-static-file-path-safety-check)**
7. **Unbounded base64 license images** stored directly inside JSON files with no size limit or type validation — potential storage/DoS concern. → **Fix: see [7.6](#76-validate-uploaded-license-images)**

### 5.2 Data & Architecture

8. **Dual source of truth** — server-side JSON files vs. client `localStorage` fallback can drift out of sync (e.g., a user registers while the backend is down, then later views the site with the backend up). → *No sample snippet in section 7 (architectural decision, not a single code fix); see section 8 for the related database migration path.*
9. **No `.gitignore` separation** for `data/*.json` — user data (even though currently empty) sits alongside source files in the repo. → *No sample snippet — a one-line `.gitignore` addition, not a code fix.*
10. **Single-file monolith** — `dashboard.html` mixes CSS, markup, and a large inline `<script>` block in one file, making it hard to test or maintain. → **Fix: see [section 9](#9-recommendation-split-dashboardhtml-into-smaller-files-plain-htmlcssjs-no-build-step)** (not in section 7 — it's a structural recommendation, not a snippet).
11. No automated tests, linting config, or CI present in the workspace. → *No sample snippet yet — out of scope for section 7's fix snippets.*

## 6. Suggested Next Steps (not yet implemented)

- [ ] Remove the hardcoded admin backdoor password; use a securely stored admin credential (env var / secrets store) or a separate provisioning flow. — **see [7.1](#71-remove-the-hardcoded-admin-backdoor)**
- [ ] Hash passwords server-side (e.g., `hashlib` + salt, or a proper KDF) before persisting. — **see [7.2](#72-hash-passwords-instead-of-storing-plaintext)**
- [ ] Introduce real server-side sessions (signed cookie or token) instead of trusting client-supplied role/name. — **see [7.3](#73-use-server-side-sessions-instead-of-trusting-the-client) and [7.7](#77-critical-enforce-real-server-side-authorization-for-role-gated-ui-and-data)**
- [ ] Escape all dynamic values before inserting into `innerHTML` (or switch to `textContent`/DOM APIs). — **see [7.4](#74-escape-dynamic-values-before-inserting-into-innerhtml)**
- [ ] Add basic input validation/size limits for uploaded license images. — **see [7.6](#76-validate-uploaded-license-images)**
- [ ] Decide on a single source of truth for user data (drop the `localStorage` fallback, or make the backend authoritative and sync explicitly). — *no snippet; see section 8 (database migration) for the longer-term direction*
- [ ] Consider splitting `dashboard.html` into separate CSS/JS/HTML files as the app grows. — **see [section 9](#9-recommendation-split-dashboardhtml-into-smaller-files-plain-htmlcssjs-no-build-step)**

## Terms Used in This Document

A few terms come up repeatedly in the findings and fix snippets below — quick definitions for anyone newer to web development:

- **XSS (Cross-Site Scripting)** — an attack where untrusted text ends up rendered as active HTML/JavaScript in someone else's browser (e.g., a malicious name field gets injected via `innerHTML`). See finding 4 / [7.4](#74-escape-dynamic-values-before-inserting-into-innerhtml).
- **CSRF (Cross-Site Request Forgery)** — an attack where a different website tricks a logged-in user's browser into submitting a request to your site, using their existing session cookie without their knowledge. See finding 5 / [7.8](#78-add-csrf-protection-and-enforce-https).
- **Hashing / salt / PBKDF2** — instead of storing a password as-is, you run it through a one-way math function ("hash") so the original password can't be recovered even if the database leaks. A "salt" is random data mixed in per-password so identical passwords don't produce identical hashes. PBKDF2 is one standard, slow-by-design hashing algorithm meant for passwords. See [7.2](#72-hash-passwords-instead-of-storing-plaintext).
- **Session / cookie** — after logging in, the server can hand the browser a small random token (stored in a cookie) that identifies "who you are" on future requests, instead of trusting whatever the browser claims. `HttpOnly` means JavaScript can't read the cookie; `Secure` means it's only sent over HTTPS; `SameSite` restricts when it's sent to reduce CSRF risk. See [7.3](#73-use-server-side-sessions-instead-of-trusting-the-client).
- **TLS / HTTPS** — encrypts traffic between browser and server so it can't be read or tampered with in transit. "Terminating TLS" means the encryption/decryption happens at a specific point (either in the app itself or a reverse proxy in front of it). See [7.8](#78-add-csrf-protection-and-enforce-https).
- **Connection pooling** — reusing a small set of already-open database connections across requests instead of opening a brand-new one every time, which is much faster under load. See [section 8.2](#82-whats-needed).
- **SQL injection** — an attack where untrusted input is concatenated directly into a SQL query string, letting an attacker change what the query does. Avoided by using parameterized queries (placeholders like `%s` filled in safely by the database driver, not string formatting). See [section 8.2](#82-whats-needed), item 8.
- **Idempotent** — an operation that can be run multiple times with the same input and produce the same end result (e.g., a migration script that skips a row it already inserted, rather than duplicating it). See [section 8.2](#82-whats-needed), item 7.

## 7. Sample Fix Snippets

These snippets are illustrative guides, not drop-in production code. Adjust to your environment before applying.

### 7.1 Remove the hardcoded admin backdoor

**Before** (`app.py` and `OptiScan.html`):
```python
ADMIN_PASSWORD = "admin.0ptisc@n0608"
...
if password == ADMIN_PASSWORD:
    role = "admin"
```

**After** — read from an environment variable, never ship a secret in source or client JS:
```python
import os

ADMIN_PASSWORD_HASH = os.environ.get("OPTISCAN_ADMIN_PASSWORD_HASH")  # set via env, not committed

def verify_admin_password(password: str) -> bool:
    if not ADMIN_PASSWORD_HASH:
        return False
    return verify_password(password, ADMIN_PASSWORD_HASH)  # see 7.2 for verify_password()
```
Remove the `ADMIN_SIGNIN_PASSWORD` constant entirely from `OptiScan.html` — the client should never need to know the admin password; it should only submit credentials to `/api/login` and let the server decide the role.

### 7.2 Hash passwords instead of storing plaintext

**Before** (`app.py`):
```python
new_user = {
    "name": name,
    "email": email,
    "password": password,   # plaintext!
    ...
}
```

**After** — salted PBKDF2 hash (stdlib only, no extra dependency):
```python
import hashlib
import os as _os
import hmac

def hash_password(password: str) -> str:
    salt = _os.urandom(16)
    digest = hashlib.pbkdf2_hmac("sha256", password.encode("utf-8"), salt, 200_000)
    return f"{salt.hex()}${digest.hex()}"

def verify_password(password: str, stored: str) -> bool:
    try:
        salt_hex, digest_hex = stored.split("$", 1)
    except ValueError:
        return False
    salt = bytes.fromhex(salt_hex)
    expected = bytes.fromhex(digest_hex)
    actual = hashlib.pbkdf2_hmac("sha256", password.encode("utf-8"), salt, 200_000)
    return hmac.compare_digest(actual, expected)

# Registration:
new_user = {
    "name": name,
    "email": email,
    "password": hash_password(password),
    ...
}

# Login:
for user in users:
    if user.get("email", "").lower() == email and verify_password(password, user.get("password", "")):
        self.send_json({"ok": True, "user": user})
        return
```
Note: prefer `bcrypt`/`argon2-cffi` if you can add a dependency; PBKDF2 via stdlib is a reasonable minimum bar.

### 7.3 Use server-side sessions instead of trusting the client

**Before**: role/name are read straight from the URL query string / `localStorage` in `dashboard.html` — nothing prevents a user from visiting `dashboard.html?role=admin`.

**After** — issue an opaque session token on login and require it for privileged calls:
```python
import secrets

SESSIONS: dict[str, dict] = {}  # token -> user record (swap for persistent store in production)

def handle_login(self) -> None:
    ...
    for user in users:
        if user.get("email", "").lower() == email and verify_password(password, user.get("password", "")):
            token = secrets.token_urlsafe(32)
            SESSIONS[token] = {"email": user["email"], "role": user["role"]}
            self.send_response(200)
            self.send_header("Set-Cookie", f"session={token}; HttpOnly; Path=/; SameSite=Lax")
            self.send_header("Content-Type", "application/json; charset=utf-8")
            body = json.dumps({"ok": True, "user": user}).encode("utf-8")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)
            return

def get_session_user(self):
    cookie_header = self.headers.get("Cookie", "")
    token = next((c.split("=", 1)[1] for c in cookie_header.split(";") if c.strip().startswith("session=")), None)
    return SESSIONS.get(token)
```
**Note:** `handle_login`, `get_session_user`, and similar helpers (like `is_safe_origin` in [7.8](#78-add-csrf-protection-and-enforce-https)) are meant to be added as methods on the `OptiScanHandler` class, not standalone functions — that's why they take `self` as their first argument.

Then gate `/api/accounts` (and any admin-only route) on `get_session_user(self)["role"] == "admin"` instead of trusting a query parameter.

### 7.4 Escape dynamic values before inserting into `innerHTML`

**Before** (`dashboard.html`):
```javascript
card.innerHTML = `
    <strong>${doctor.name}</strong>
    <div>${doctor.qualifications || 'Specialist'}</div>
`;
```

**After** — escape untrusted strings, or avoid `innerHTML` entirely:
```javascript
function escapeHtml(value) {
    return String(value ?? '').replace(/[&<>"']/g, (ch) => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
    }[ch]));
}

card.innerHTML = `
    <strong>${escapeHtml(doctor.name)}</strong>
    <div>${escapeHtml(doctor.qualifications || 'Specialist')}</div>
`;
```
Or build nodes with `textContent`:
```javascript
const strong = document.createElement('strong');
strong.textContent = doctor.name;
card.appendChild(strong);
```

### 7.5 Fix the static file path-safety check

**Before** (`app.py`):
```python
def serve_static_file(self, filename: str) -> None:
    target = (BASE_DIR / filename).resolve()
    if not target.is_file() or BASE_DIR not in target.parents and target != BASE_DIR:
        self.send_error(403, "Forbidden")
        return
```

**After** — make operator precedence explicit and confirm the resolved path is actually inside `BASE_DIR`:
```python
def serve_static_file(self, filename: str) -> None:
    target = (BASE_DIR / filename).resolve()
    is_inside_base = target == BASE_DIR or BASE_DIR in target.parents
    if not target.is_file() or not is_inside_base:
        self.send_error(403, "Forbidden")
        return
```

### 7.6 Validate uploaded license images

**Before** (`app.py`): `licenseImage` is accepted and stored with no checks.

**After** — enforce a max size and expect a `data:image/...;base64,` prefix:
```python
import base64

MAX_LICENSE_IMAGE_BYTES = 3 * 1024 * 1024  # 3 MB

def validate_license_image(license_image) -> bool:
    if not isinstance(license_image, str) or not license_image.startswith("data:image/"):
        return False
    try:
        _, b64_data = license_image.split(",", 1)
    except ValueError:
        return False
    try:
        decoded = base64.b64decode(b64_data, validate=True)
    except Exception:
        return False
    return len(decoded) <= MAX_LICENSE_IMAGE_BYTES

# In handle_register():
if role == "medical-professional":
    if not qualifications or not validate_license_image(license_image):
        self.send_json({"ok": False, "error": "A valid license image (max 3 MB) is required."}, 400)
        return
```

### 7.7 [CRITICAL] Enforce real server-side authorization for role-gated UI and data

**Before**: role comes from the URL/`localStorage` client-side, and `/api/accounts` returns all data (including plaintext passwords) to any caller with no checks.

**After** — add a session-aware `/api/me` endpoint and gate every privileged route on the *server-verified* role (builds on the session mechanism from 7.3):
```python
# app.py — add alongside the existing routes
if route == "/api/me":
    session_user = self.get_session_user()
    if not session_user:
        self.send_json({"ok": True, "authenticated": False, "role": "patient"})
    else:
        self.send_json({"ok": True, "authenticated": True, "role": session_user["role"], "email": session_user["email"]})
    return

def handle_accounts(self) -> None:
    session_user = self.get_session_user()
    if not session_user or session_user.get("role") != "admin":
        self.send_json({"ok": False, "error": "Admin access required."}, 403)
        return

    users = load_json(USERS_FILE, [])
    pending = load_json(PENDING_FILE, [])
    # Never return password hashes to the client, even for admins
    safe_users = [{k: v for k, v in u.items() if k != "password"} for u in users]
    safe_pending = [{k: v for k, v in p.items() if k != "password"} for p in pending]
    self.send_json({"ok": True, "users": safe_users, "pending": safe_pending})
```
Also strip the `password` field before echoing the user object back from `handle_login`:
```python
safe_user = {k: v for k, v in user.items() if k != "password"}
self.send_json({"ok": True, "user": safe_user})
```

On the frontend, stop trusting the URL/`localStorage` for anything privileged — ask the server who you actually are:
```javascript
async function fetchSessionRole() {
    try {
        const response = await fetch('/api/me', { credentials: 'include' });
        if (!response.ok) return { authenticated: false, role: 'patient' };
        return await response.json();
    } catch (error) {
        return { authenticated: false, role: 'patient' };
    }
}

const session = await fetchSessionRole();
currentRole = session.role || 'patient';
isAdminMode = Boolean(session.authenticated && currentRole === 'admin');
```
The URL query string / `localStorage` can still be used for *display* purposes (e.g. a guest's chosen name), but must never be trusted to grant access to the Admin Panel, Patient Dashboard, or any `/api/*` route.

### 7.8 Add CSRF protection and enforce HTTPS

**Before**: `POST /api/register` and `POST /api/login` accept requests from any origin with no CSRF defense, and the server runs plain HTTP with no redirect/enforcement to TLS.

**CSRF — check the request's Origin (works alongside the `SameSite=Lax` session cookie from 7.3):**
```python
ALLOWED_ORIGINS = {"https://your-domain.example"}  # set via env var in production

def is_safe_origin(self) -> bool:
    origin = self.headers.get("Origin") or self.headers.get("Referer")
    if not origin:
        return False
    return any(origin.rstrip("/").startswith(allowed) for allowed in ALLOWED_ORIGINS)

def handle_register(self) -> None:
    if not self.is_safe_origin():
        self.send_json({"ok": False, "error": "Invalid request origin."}, 403)
        return
    ...
```
Apply the same `is_safe_origin()` check at the top of `handle_login()` (and any future state-changing `POST`/`PUT`/`DELETE` route). `SameSite=Lax` on the session cookie (already set in 7.3) already blocks the cookie from being sent on most cross-site `POST`s — the Origin check adds defense-in-depth for browsers/clients that don't enforce `SameSite`.

**HTTPS — terminate TLS in front of the app, or directly via the stdlib `ssl` module:**
```python
import ssl

def run_server():
    httpd = ThreadingHTTPServer(("0.0.0.0", 8443), OptiScanHandler)
    context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
    context.load_cert_chain(certfile="cert.pem", keyfile="key.pem")
    httpd.socket = context.wrap_socket(httpd.socket, server_side=True)
    httpd.serve_forever()
```
For a simpler local/prototype setup, it's often easier to put a reverse proxy (nginx, Caddy) in front of `app.py` to terminate TLS and forward plain HTTP internally — either way, once HTTPS is in place:
- Add the `Secure` flag to the session cookie from 7.3 (`Set-Cookie: session=...; HttpOnly; Secure; Path=/; SameSite=Lax`) so it's never sent over plain HTTP.
- Send a `Strict-Transport-Security: max-age=31536000; includeSubDomains` response header to instruct browsers to always use HTTPS for this host.
- If plain HTTP must stay reachable during a transition, respond to HTTP requests with a redirect to the HTTPS URL instead of serving content directly.

## 8. Planned Feature: Migrate `users.json` / `pending.json` to Local PostgreSQL

_Status: assessment only — not yet implemented._

### 8.1 Current state
`app.py` has no external dependencies today — everything is stdlib. `load_json()`/`save_json()` read/write the *entire* file on every request, with no schema, no locking, and no transactions. `ThreadingHTTPServer` spawns a new thread per request, so concurrent writes already carry a race-condition risk (last write wins, no atomicity).

### 8.2 What's needed

**1. Local PostgreSQL setup** — install PostgreSQL locally (or run via Docker) and create a dedicated database + role for OptiScan.

**2. New dependency** — this becomes the project's *first* external dependency: `psycopg2-binary` (or `psycopg[binary]` for psycopg3). Requires a `requirements.txt` and a virtual env going forward.

**3. Schema design** — two tables mirroring the current JSON shape, normalized slightly:
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL DEFAULT 'patient',
    active BOOLEAN NOT NULL DEFAULT true,
    is_qualified BOOLEAN NOT NULL DEFAULT false,
    qualifications TEXT,
    registered_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE pending_registrations (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    role TEXT NOT NULL,
    qualifications TEXT,
    license_image_path TEXT,   -- store on disk / blob storage, not base64 in a TEXT/JSON column
    requested_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```
Storing license images as files on disk (path only in the DB) is strongly recommended over base64-in-column — keeps rows small and avoids the "unbounded base64" issue already flagged in section 5.1.

**4. Connection handling** — because requests run on separate threads, use a small connection pool (`psycopg2.pool.ThreadedConnectionPool`) rather than a single shared connection or a fresh connection per request.

**5. Code changes in `app.py`** — replace `load_json`/`save_json` calls with parameterized SQL in:
- `ensure_store()` → `CREATE TABLE IF NOT EXISTS ...`
- `handle_register()` → `INSERT INTO users / pending_registrations ...` (uniqueness now enforced by the `UNIQUE` constraint instead of a Python list scan)
- `handle_login()` → `SELECT ... WHERE email = %s`
- `handle_accounts()` → `SELECT * FROM users`, `SELECT * FROM pending_registrations`

**6. Config/secrets** — DB host/port/name/user/password via environment variables, never hardcoded (same principle as the admin-password fix in section 7.1).

**7. One-off data migration script** — reads the current `data/users.json` and `data/pending.json` and inserts rows into Postgres (idempotent — skip/upsert on duplicate email).

**8. Security note** — all queries must be parameterized (`%s` placeholders via psycopg2), never string-formatted, to avoid introducing SQL injection as a new attack surface.

**9. Natural pairing with existing fixes** — since this touches `handle_register`/`handle_login` anyway, it's efficient to combine this migration with the password-hashing (7.2) and session (7.3 / 7.7) fixes in the same pass, rather than editing those functions twice.

### 8.3 Future schema expansion ideas

_These are optional follow-ons once the base migration (8.1–8.2) is in place — not required for the initial cutover._

**Move license images out of the database entirely (blob/file storage).** Even with `license_image_path` instead of base64-in-column (8.2 item 3), the images themselves still need a home. Options, in order of simplicity:
- Local disk under a dedicated `data/uploads/licenses/` folder (outside the served static roots), with the DB storing only the relative path — simplest option, fine for a local/single-instance deployment.
- Object storage (e.g., Azure Blob Storage) if/when the app moves beyond a single local server — the DB would store a blob URL/key instead of a filesystem path, and `handle_register`/admin review would upload/fetch via the storage SDK instead of `open()`.
Either way, keep the same principle from 8.2: never store the raw image bytes as a base64 string in a `TEXT`/`JSON` column.

**Split `profile` data out of `users`.** Currently profile fields (bio, contact details, doctor-specific fields like qualifications) are mixed into the same row/object as auth data. Consider a separate `user_profiles` table:
```sql
CREATE TABLE user_profiles (
    user_id INTEGER PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    bio TEXT,
    contact_phone TEXT,
    specialty TEXT,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```
This keeps the `users` table focused on identity/auth (email, password hash, role) and lets profile data evolve independently — e.g., adding new profile fields later doesn't touch the auth-critical table at all.

**Split `chats` out of `localStorage` and into their own tables.** Chat data (`optiScanMasterChats`) currently lives only in the browser's `localStorage`, which is part of the "dual source of truth" issue already flagged in finding 8 (section 5.2). A relational shape once chats move server-side:
```sql
CREATE TABLE chat_threads (
    id SERIAL PRIMARY KEY,
    patient_user_id INTEGER NOT NULL REFERENCES users(id),
    professional_user_id INTEGER NOT NULL REFERENCES users(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE chat_messages (
    id SERIAL PRIMARY KEY,
    thread_id INTEGER NOT NULL REFERENCES chat_threads(id) ON DELETE CASCADE,
    sender_user_id INTEGER NOT NULL REFERENCES users(id),
    body TEXT NOT NULL,
    sent_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```
This also naturally solves the client-side authorization gap (finding 3 / section 7.7) for chats — a `GET /api/chats/:threadId` endpoint can check `sender_user_id`/`patient_user_id`/`professional_user_id` against the server-verified session user instead of trusting whatever thread ID the client asks for.

**Split `patient records` out into their own table.** The care/patient-dashboard data (currently derived ad hoc from `localStorage` "patient registry" helpers like `ensurePatientRecord`) would become:
```sql
CREATE TABLE patient_records (
    id SERIAL PRIMARY KEY,
    patient_user_id INTEGER NOT NULL REFERENCES users(id),
    assigned_professional_id INTEGER REFERENCES users(id),
    notes TEXT,
    last_scan_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```
Keeping this separate from `users`/`user_profiles` reflects that patient records are clinical data with different access rules (only the assigned professional or the patient themselves should read it), which maps cleanly onto server-side authorization checks rather than the current client-side `canAccessPatient()` logic.

**Why this ordering matters:** the base `users`/`pending_registrations` migration (8.1–8.2) should land first and be stable before splitting out these satellite tables — each of `user_profiles`, `chat_threads`/`chat_messages`, and `patient_records` depends on `users.id` existing as a real foreign key, and each is a natural opportunity to close a client-side-trust gap (chats and patient records in particular) at the same time the data moves server-side.

### 8.4 Rough effort estimate
Small-to-medium: Postgres setup (~30 min) + schema/migration script (~1 hr) + `app.py` refactor (~2–3 hrs) + testing (~1 hr). The schema-expansion ideas in 8.3 are additional, separate follow-on work once the base migration is stable.

## 9. Recommendation: Split `dashboard.html` into Smaller Files (Plain HTML/CSS/JS, No Build Step)

_Status: recommendation only — not yet implemented. Directly addresses finding 10 in section 5.2._

### 9.1 Current state
`dashboard.html` is ~1,900 lines in a single file:
- Lines ~1–369: an inline `<style>` block (on top of the separate `style.css`).
- Lines ~370–624: markup for every tab (Homepage, Scanner, Information, Chats, Patient Dashboard, Profile, Settings, Admin Panel) all in one document.
- Lines ~625–1913: a single inline `<script>` block containing 30+ functions covering theme/font handling, the doctor directory, chat rendering, patient/care dashboard logic, the admin panel, and the camera/scanner analysis stub.

This makes the file hard to navigate, hard to diff in reviews, and risks naming collisions since every function shares one global scope.

### 9.2 Goal
Split the file into multiple smaller files **without introducing a bundler, framework, or build step** — the app must keep working by simply being served as static files from `app.py`, exactly as today.

### 9.3 Recommended file layout
```
Website/
  dashboard.html            — shell only: <head>, tab containers, <script> tags in load order
  css/
    dashboard.css           — the inline <style> block, moved out verbatim
  js/
    dashboard-state.js       — getStoredUser(), session/theme/font helpers, shared constants
    dashboard-doctors.js     — getDoctorDirectory(), renderDoctorDirectory()
    dashboard-chat.js        — loadMasterChatDb/saveMasterChatDb, rebuildSidebarChannels, renderChatThreadLogs
    dashboard-care.js        — patient registry, canAccessPatient, acceptPatient, renderCareDashboard
    dashboard-admin.js       — renderAdminPanels()
    dashboard-scanner.js     — analyzeEyeImageFromVideo, renderAiAnalysis, stopCamera
    dashboard-main.js        — bootstrap/init: wires up tab switching and calls each module's init on DOMContentLoaded
```

### 9.4 How to load multiple JS files with no build step
Two options, both work with plain `<script>` tags served as static files:

**Option A — plain scripts + shared globals (least change from today):**
```html
<link rel="stylesheet" href="css/dashboard.css">
...
<script src="js/dashboard-state.js"></script>
<script src="js/dashboard-doctors.js"></script>
<script src="js/dashboard-chat.js"></script>
<script src="js/dashboard-care.js"></script>
<script src="js/dashboard-admin.js"></script>
<script src="js/dashboard-scanner.js"></script>
<script src="js/dashboard-main.js"></script>
```
Scripts execute in order and share the same global scope, so this is the most mechanical way to split the existing code with minimal rewriting — just cut/paste functions into the right file.

**Option B — native ES modules (a bit more upfront work, better isolation):**
```html
<script type="module" src="js/dashboard-main.js"></script>
```
```javascript
// dashboard-main.js
import { getStoredUser, applyDashboardTheme } from './dashboard-state.js';
import { renderDoctorDirectory } from './dashboard-doctors.js';
import { renderCareDashboard } from './dashboard-care.js';
import { renderAdminPanels } from './dashboard-admin.js';

document.addEventListener('DOMContentLoaded', () => {
    applyDashboardTheme();
    renderDoctorDirectory();
    // ... wire up tab click handlers, call render*/init* functions per tab
});
```
```javascript
// dashboard-state.js
export function getStoredUser() { /* ... */ }
export function applyDashboardTheme(theme) { /* ... */ }
```
`type="module"` is natively supported by all modern browsers — no bundler required — and gives each file its own scope (no accidental global collisions), at the cost of needing explicit `export`/`import` statements.

### 9.5 Splitting the HTML markup itself (optional, lower priority)
The inline `<script>`/`<style>` split above gives the biggest maintainability win with the least risk. Splitting the *markup* per tab is optional and riskier because injected HTML fetched at runtime does not auto-execute embedded `<script>` tags. If desired later:
```javascript
async function loadPartial(url, containerId) {
    const html = await (await fetch(url)).text();
    document.getElementById(containerId).innerHTML = html;
}
// e.g. loadPartial('partials/admin-panel.html', 'adminTabContent');
```
Keep all behavior in the JS module files (section 9.4), and use partials purely for markup — never rely on `<script>` tags inside a fetched partial to run.

### 9.6 A required backend change to support this
`app.py`'s `serve_static_file` routing currently only serves a fixed, hardcoded list of filenames (`/`, `/dashboard`, `/dashboard.html`, `/style.css`). Splitting into `css/dashboard.css` and multiple files under `js/` means the route table (or the static-file resolution logic) needs to be generalized to serve files under those subfolders. When doing so, apply the path-safety fix from section 7.5 (`is_inside_base` check) rather than adding more one-off hardcoded filenames, so arbitrary path traversal isn't accidentally introduced while generalizing static serving.

### 9.7 Suggested migration order (incremental, low risk)
1. Move the inline `<style>` block to `css/dashboard.css` and add a `<link>` — pure mechanical move, verify visually.
2. Move the single `<script>` block to one `js/dashboard.js` file (no split yet) — confirms static serving of `.js` files works end-to-end.
3. Update `app.py` to serve the new `css/`/`js/` paths safely (section 9.6).
4. Incrementally split `js/dashboard.js` into the topic-based files from section 9.3, one tab/feature at a time, testing after each move.
5. (Optional, later) Convert to ES modules (`type="module"`) once the split is stable, for proper scoping.

---
*This document tracks analysis only. See `ANALYSIS.txt` for a plain-text copy of the same findings.*
