# JWT Token Based Authentication (FastAPI)

This repository is a minimal FastAPI project demonstrating JWT token-based authentication with password hashing and a simple user model stored in SQLite via SQLAlchemy.

---

## Contents

- `auth.py` — Authentication router: user creation, login (token generation), helpers for hashing and verification, and JWT creation.
- `main.py` — FastAPI app entrypoint; mounts the `auth` router and creates DB tables.
- `models.py` — SQLAlchemy `User` model.
- `database.py` — SQLAlchemy engine, session factory, and Base.

---

## Goals / Contract

- Inputs: username and password (for registration and login). For token creation: username and user id are embedded in the JWT.
- Outputs: On registration, a created user response with `id` and `username`. On login, an access token (JWT) and token type.
- Error modes: validation (short/too-long password), duplicate username (400), authentication failure (401), unexpected server errors (500).

---

## Quick Setup (Windows PowerShell)

1. Create and activate a virtual environment (recommended):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies (recommended minimal set):

```powershell
pip install fastapi uvicorn sqlalchemy passlib[bcrypt] bcrypt python-jose
```

Optionally create a `requirements.txt`:

```text
fastapi
uvicorn
sqlalchemy
passlib[bcrypt]
bcrypt
python-jose
```

3. Start the server (from repository root):

```powershell
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

The app will create a local SQLite DB `test.db` (see `database.py`) and create the `users` table on first run.

---

## API Endpoints

1. POST /auth/
   - Purpose: Create a new user.
   - Request JSON body: `{ "username": "alice", "password": "secret123" }`
   - Responses:
     - 201 Created: `{ "id": 1, "username": "alice" }`
     - 400 Bad Request: `"Username already exists"` (duplicate)
     - 422 Unprocessable Entity: validation error (e.g., password >72 bytes when encoded, or too short)
     - 500 Internal Server Error: unexpected server error (committed as HTTPException with message)

   - Example (PowerShell):

```powershell
Invoke-RestMethod -Uri http://127.0.0.1:8000/auth/ -Method POST -Body (@{username='alice'; password='secret123'} | ConvertTo-Json) -ContentType 'application/json'
```

2. POST /auth/token
   - Purpose: Exchange username+password for an access token (OAuth2 password grant endpoint).
   - Request: form-encoded fields `username` and `password` (not JSON). `OAuth2PasswordRequestForm` is used by FastAPI.
   - Successful response: `{ "access_token": "<JWT>", "token_type": "bearer" }`
   - 401 Unauthorized: incorrect credentials

   - Example (PowerShell):

```powershell
# Form-encoded POST
Invoke-RestMethod -Uri http://127.0.0.1:8000/auth/token -Method POST -Body @{username='alice'; password='secret123'} -ContentType 'application/x-www-form-urlencoded'
```

3. GET / (root)
   - The example `main.py` has a root endpoint that expects an authenticated user object (this is placeholder logic and will return 401 if user is None).

---

## Key implementation notes

- Password hashing
  - Uses `passlib` CryptContext with the `bcrypt` scheme. Bcrypt has a 72-byte input limit. To avoid passing data exceeding that limit to bcrypt we added a Pydantic validator that checks the UTF-8 encoded length and denies passwords longer than 72 bytes.
  - The validator also enforces a minimal password length (6 chars). Adjust as needed.

- JWT generation
  - `create_access_token` builds the JWT payload with `sub` (subject = username), `id` (user id), and numeric `iat` and `exp` claims (UNIX timestamps). This reduces compatibility problems between different JWT libraries.
  - The secret key is currently hard-coded in `auth.py`. For production, do not hardcode secrets — instead read from environment variables (e.g., `os.environ['SECRET_KEY']`) or a secrets manager.

- Database
  - Uses SQLite (`sqlite:///./test.db`) with SQLAlchemy. `models.Base.metadata.create_all(bind=engine)` is called in `main.py` so tables are created automatically when the server starts.

- Error handling
  - Registration commit is wrapped in try/except with rollback and a readable HTTP 500 if something goes wrong.
  - Duplicate username is checked before commit and returns 400.

---

## Troubleshooting

1. Error: "password cannot be longer than 72 bytes"
   - Root cause: bcrypt input limit exceeded. Fix: choose a shorter password or ensure the client trims input. The repo includes a validator to reject too-long passwords and return a 422.

2. Error from `passlib` or `bcrypt` like `module 'bcrypt' has no attribute '__about__'`
   - This can be caused by an incompatible or broken `bcrypt` installation. Try reinstalling:

```powershell
pip uninstall bcrypt
pip install bcrypt
pip install --upgrade passlib
```

3. Database errors / operational errors
   - Make sure `main.py` was executed by the server so `Base.metadata.create_all(bind=engine)` creates tables. If `users` table is missing, restart the server and check the console for errors.

4. JWT errors
   - If `jwt.encode` or `jwt.decode` complains, verify `python-jose` is installed (not `PyJWT` — this code uses `jose.jwt`).

---

## Security notes

- Do not keep the `SECRET_KEY` in source control. Use environment variables and rotate periodically.
- Use HTTPS in production so tokens and credentials are encrypted over the wire.
- Consider using stronger password rules and rate-limiting login attempts to mitigate brute-force.
- Store refresh tokens securely if adding refresh flows.

---

## Suggested next improvements

- Move configuration (SECRET_KEY, DB URL, token expiry) to environment variables using `pydantic.BaseSettings`.
- Add unit tests for auth flows (register, login, token decode, invalid credentials, duplicate username).
- Add OpenAPI docs examples and schemas for better dev experience (FastAPI already serves docs at `/docs`).
- Add role/permission fields for more complex access control.
- Add migrations (Alembic) for production DB schema management.

---

## Example small test script (Python) - `tests/test_auth_quick.py`

```python
import requests

base = "http://127.0.0.1:8000"

# create user
r = requests.post(base + "/auth/", json={"username": "alice", "password": "secret123"})
print(r.status_code, r.json())

# login
r2 = requests.post(base + "/auth/token", data={"username": "alice", "password": "secret123"})
print(r2.status_code, r2.json())
```

Run this after the server is running. Adjust host/port as needed.

---

## Where to look in code

- `auth.py` — registration (`create_user`), login (`login_for_access_token`), `authenticate_user`, `create_access_token`.
- `models.py` — `User` model.
- `database.py` — engine/session setup.
- `main.py` — FastAPI app mounting and DB table creation.

---

If you'd like, I can also:
- Create a `requirements.txt` with exact pinned versions and add the small test script into a `tests/` folder.
- Replace the hard-coded `SECRET_KEY` with environment-configured settings and show you how to run locally with an `.env` file.

Tell me which extras you want and I'll add them next.
