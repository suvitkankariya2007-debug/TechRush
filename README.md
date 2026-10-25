# VaultID — Session & Device Backend

**FastAPI modules for session tracking, device recognition, and global logout.**

This repository, named `TechRush`, contains the `Vaultid_backend` portion of a larger authentication project. It focuses on the session layer that an OTP or WebAuthn login flow would call after verifying identity.

[Routes](Vaultid_backend/app/routes.py) · [Session manager](Vaultid_backend/app/session_manager.py) · [Device recognition](Vaultid_backend/app/device_recognition.py) · [Revocation](Vaultid_backend/app/revocation.py) · [SQL schema](Vaultid_backend/sql/schema.sql)

## Repository scope

| Component | Present in this repository |
| --- | --- |
| Session lifecycle | JWT signing/verification, persisted session records, active-session listing, refresh helper |
| Device signal | SHA-256 hash of IP address and User-Agent, historical login count, simple trust score |
| Global logout | Deactivates a user's session rows and writes an audit event |
| Storage | Shared asyncpg pool and PostgreSQL schema for `active_sessions` and `login_history` |
| API integration | FastAPI router under `/api/v1/auth` |
| External modules | Registration, OTP/WebAuthn identity checks, risk model, and complete frontend are not included |
| Notifications/dashboard | Hooks are placeholders that currently print messages |

**Status:** Integration prototype. There is no standalone FastAPI `main.py`, dependency manifest, or complete login application in this checkout. The risk score is an input supplied by another component; no trained AI risk model is implemented here.

## Request flow

1. An upstream login module verifies the user's identity.
2. Session code hashes the supplied IP/User-Agent pair and queries prior session records for a device signal.
3. A signed JWT and database session record are created.
4. Protected routes validate both the JWT and the session's active flag.
5. Global logout marks the user's session rows inactive and records the event.

## Endpoint map

| Method | Path | Intended role |
| --- | --- | --- |
| `POST` | `/api/v1/auth/session/start` | Called by a trusted identity-verification module after successful login |
| `GET` | `/api/v1/auth/session/active` | Lists session records for the bearer-token user |
| `POST` | `/api/v1/auth/session/refresh` | Calls the refresh helper with a token |
| `POST` | `/api/v1/auth/logout-all` | Revokes the authenticated user's sessions |

The current route signatures use query parameters for `user_id`, `risk_score`, and the refresh `token`; bearer-protected routes use the `Authorization` header. See [routes.py](Vaultid_backend/app/routes.py) for the exact contract.

## Integration guide

Run integration work from `Vaultid_backend/`, since the modules import `app.*`.

| Requirement | Configuration |
| --- | --- |
| Python packages referenced by source | `fastapi`, `asyncpg`, `PyJWT`; an ASGI server such as `uvicorn` for the host application |
| PostgreSQL connection | `DATABASE_URL` environment variable |
| JWT signing | `JWT_SECRET_KEY`, `TOKEN_EXPIRATION_MINUTES`; current algorithm is HS256 |
| Tables | Apply [sql/schema.sql](Vaultid_backend/sql/schema.sql) to a local development database |
| Host app | Import `app.routes.router` into the project's shared FastAPI instance |

Example host-application integration:

```python
from fastapi import FastAPI
from app.routes import router as session_router

app = FastAPI()
app.include_router(session_router)
```

This snippet illustrates router registration; it is not a supplied standalone service or a production authentication configuration. The shared host should also manage pool shutdown through `app.database.close_pool`.

The schema creates the session and audit tables plus indexes. Its comments expect a UUID user identity from the wider project; the tables do not enforce a foreign key to a `users` table.

## Implementation boundaries

- **Identity verification:** The session-start route has no authentication dependency in this module. It must not be exposed as a public login shortcut accepting arbitrary user IDs.
- **Refresh:** The refresh helper validates JWT signature/expiry but does not independently check the old session's active flag. Rotation and revocation handling need hardening before use as a secure refresh flow.
- **Device recognition:** IP/User-Agent hashing is a heuristic signal, not proof of device ownership or identity.
- **Configuration:** The source includes development defaults. Supply your own signing secret and database configuration in the host environment.
- **Side effects:** Notification and dashboard refresh hooks are stubs; only the audit insert is database-backed.

The documentation describes the checked-in modules. No full login, database integration, or production-security verification was performed as part of this repository presentation update.
