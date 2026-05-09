# Mingboard Backend

Backend service for **Mingboard**, a collaborative writing app like Google Docs where multiple users can work on shared text boards in real time.

This repository is **backend only**. A React frontend will be built separately.

## Product Requirements

- Users sign in using Google authentication.
- Multiple boards can exist, a board exists only if it has a name.
- Every authenticated user can:
  - View all boards
  - Create board content
  - Edit board content collaboratively
- Only users with `admin` role can delete boards.

## Tech Stack

- Python 3.11+
- Django + Django REST Framework
- PostgreSQL
- Django Channels (WebSockets for real-time collaboration)
- Google OAuth (via `django-allauth` or equivalent)

## Core Domain Model

### User
- `id`
- `email` (unique)
- `display_name`
- `avatar_url`
- `role` (`admin` or `user`)
- `created_at`, `updated_at`

### Board
- `id`
- `name` (not null, must have a name)
- `content` (text)
- `created_by` (FK -> User)
- `created_at`, `updated_at`
- `is_deleted` (for soft delete strategy)

## Access Rules

- **Authenticated users**: list boards, read board details, create boards, edit board content.
- **Admin only**: delete any board.
- **Unauthenticated users**: no board access.

## High-Level Architecture

```text
React Frontend (separate repo)
            |
            v
     Django REST API
            |
            +---- PostgreSQL (persistent data)
            |
            +---- WebSocket Gateway (live edits)
```

## Project Setup 

### 1) Clone and open project

```bash
git clone this repo
cd mingboard-backend
```

### 2) Create and activate virtual environment

Windows (PowerShell):

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3) Install dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4) Create PostgreSQL database

Create a DB (example name: `mingboard_db`) and a DB user with password.

### 5) Configure environment variables

Create a `.env` file in project root:

```env
DEBUG=True
SECRET_KEY=replace-with-a-secure-secret
ALLOWED_HOSTS=127.0.0.1,localhost

# PostgreSQL URL format:
# postgresql://USER:PASSWORD@HOST:PORT/DB_NAME
DATABASE_URL=postgresql://<user>>:<pw>@127.0.0.1:5432/<db_name>

GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_REDIRECT_URI=http://127.0.0.1:8000/auth/google/callback
```

### 6) Run migrations

```bash
python manage.py migrate
```

### 7) Create superuser (admin)

```bash
python manage.py createsuperuser
```

### 8) Run backend server

```bash
python manage.py runserver
```

Backend starts at `http://127.0.0.1:8000`.

## API Scope (Backend)

- Auth
  - `GET /auth/google/login`
  - `GET /auth/google/callback`
  - `POST /auth/logout`
  - `GET /auth/me`
- Boards
  - `GET /boards`
  - `POST /boards`
  - `GET /boards/{id}`
  - `PATCH /boards/{id}`
  - `DELETE /boards/{id}` (admin only)
- Realtime
  - `WS /ws/boards/{id}`

## TODO: Delivery Checklist

## Phase 1 - Project Setup

- [ ] Initialize Django project and apps (`users`, `boards`, `collab`).
- [ ] Configure environment management (`.env`, settings split by env).
- [ ] Set up PostgreSQL connection and initial local DB.
- [ ] Add core dependencies (DRF, auth libs, channels).
- [ ] Configure base logging and error response format.

## Phase 2 - Authentication (Google OAuth)

- [ ] Create Google Cloud OAuth credentials.
- [ ] Configure OAuth redirect URIs for local/dev/prod.
- [ ] Implement Google sign-in flow in backend.
- [ ] Persist user profile on first login.
- [ ] Implement `/auth/me` endpoint for session/user info.
- [ ] Add logout and token/session invalidation logic.
- [ ] Add auth tests (login callback, invalid token, unauthorized access).

## Phase 3 - Roles and Permissions

- [ ] Add `role` field to user model (`admin`, `user`).
- [ ] Seed at least one admin user for each environment.
- [ ] Implement permission classes/middleware:
  - [ ] Authenticated users can read/create/update boards.
  - [ ] Only admin can delete boards.
- [ ] Add unit tests for permission matrix.

## Phase 4 - Board CRUD

- [ ] Create board model and migrations.
- [ ] Implement serializers and validation (title/content constraints).
- [ ] Build REST endpoints for list/create/detail/update/delete.
- [ ] Add pagination + ordering for board lists.
- [ ] Add API tests for all board endpoints and edge cases.

## Phase 5 - Real-Time Collaboration

- [ ] Set up Channels and ASGI routing.
- [ ] Implement WebSocket endpoint per board.
- [ ] Broadcast updates to all clients in board room.
- [ ] Handle basic concurrency strategy (last write wins or versioning).
- [ ] Save updates safely to DB with timestamps/revision tracking.
- [ ] Add reconnect/resync behavior for clients joining late.
- [ ] Add integration tests for websocket collaboration flow.




