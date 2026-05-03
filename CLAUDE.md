# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Structure

```
tinder-clone/
├── ui/      # React + TypeScript frontend
└── api/     # Python FastAPI backend
```

---

## UI (React + TypeScript)

### Setup
```bash
cd ui
npm install
```

### Commands
```bash
npm run dev          # start dev server
npm run build        # production build
npm run lint         # lint check
npm test             # run tests
npm test -- -t "name"  # run single test
```

### Architecture

```
ui/src/
├── assets/              # Static files: images, fonts, global CSS
├── components/          # Reusable UI components (not tied to any route)
│   └── UserCard/
│       ├── UserCard.tsx
│       ├── UserCard.test.tsx
│       └── index.ts
├── pages/               # Route-level components — compose components, thin logic
│   └── DiscoverPage.tsx
├── hooks/               # Custom React hooks — data fetching, business logic
│   ├── useAuth.ts
│   └── useMatches.ts
├── api/                 # Axios client + one file per API resource
│   ├── client.ts        # Base Axios instance with interceptors
│   ├── auth.ts
│   └── users.ts
├── store/               # Zustand global state — only truly global state
│   ├── authStore.ts     # Authenticated user, token
│   └── uiStore.ts       # Theme, modals, toasts
├── router/              # React Router config
│   ├── index.tsx        # Route definitions
│   └── ProtectedRoute.tsx
├── types/               # Shared TypeScript interfaces (mirrors API schemas)
│   └── index.ts
├── utils/               # Pure functions with no side effects
│   └── formatDate.ts
├── constants/           # App-wide constants and enums
│   └── index.ts
└── App.tsx
```

### Layer responsibilities

| Layer | Responsibility | Rule |
|-------|---------------|------|
| `pages/` | Compose layout from components | No direct API calls — use hooks |
| `components/` | Render UI, emit events via props | No API calls, no store access |
| `hooks/` | Fetch data, manage local async state | Import from `api/`, return `{ data, isLoading, error }` |
| `api/` | HTTP calls only | No state, no side effects beyond the request |
| `store/` | Cross-page global state | Only for auth, UI prefs — not server data |
| `types/` | Shared interfaces | Mirror FastAPI response schemas |

### State management rules

- **Server state** (API data) → managed in hooks with `useState` / `useEffect` or TanStack Query
- **Global client state** (auth, theme) → Zustand store
- **Local UI state** (open/close, form input) → `useState` inside the component
- Never put API response data into Zustand — it creates a stale cache problem

### Component rules

- One component per file, co-locate its test and `index.ts`
- Component filenames: PascalCase (`UserCard.tsx`)
- Props interface defined in the same file, named `[Component]Props`
- No component longer than ~150 lines — split into sub-components
- No direct store access inside a component — receive data via props or hooks

### Naming conventions

| Thing | Convention | Example |
|-------|-----------|---------|
| Component file | PascalCase | `SwipeCard.tsx` |
| Hook file | camelCase, `use` prefix | `useSwipeGesture.ts` |
| Store file | camelCase, `Store` suffix | `authStore.ts` |
| API file | camelCase, resource name | `matches.ts` |
| Type/Interface | PascalCase | `UserProfile` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_PHOTOS` |

### Environment variables

All env vars must be prefixed `VITE_` to be accessible in the browser:

```
VITE_API_URL=http://localhost:8000
VITE_WS_URL=ws://localhost:8000
```

### Routing

- Protected routes wrapped in `<ProtectedRoute>` that checks auth store
- Lazy-load page components with `React.lazy` + `Suspense` for code splitting
- Route definitions centralized in `ui/src/router/index.tsx`

---

## API (Python FastAPI)

### Setup
```bash
cd api
uv sync                 # install all deps (creates .venv automatically)
cp .env.example .env    # configure environment
```

### Commands
```bash
# Start services (database, redis, etc.)
docker compose up -d

# Local development
uv run uvicorn app.main:app --reload   # start dev server (port 8000)
uv run pytest                          # run all tests (requires docker compose running)
uv run pytest tests/test_foo.py        # run single file
uv run pytest -k "test_name"           # run single test
uv run black .                         # format code
uv run ruff .                          # lint check

# Add / remove dependencies
uv add fastapi                         # add production dep
uv add --dev pytest                    # add dev dep
uv remove somepackage                  # remove dep

# Docker — development (hot reload, volumes)
docker compose -f docker-compose.dev.yml up --build

# Docker — production (hardened, no volumes)
docker compose -f docker-compose.prod.yml up -d --build
```

### Package management (uv)
- Dependencies defined in `api/pyproject.toml`
- Lock file: `api/uv.lock` — always commit this file
- Never edit `uv.lock` manually — it is fully managed by uv
- Run `uv sync` after pulling changes to update your local `.venv`

### Architecture
```
api/
├── app/
│   ├── main.py         # FastAPI app entry point, router registration
│   ├── models/         # SQLAlchemy database models (User, Match, Like, Message)
│   ├── routes/         # API route handlers grouped by resource
│   ├── services/       # Business logic (matching algorithm, notifications)
│   ├── schemas/        # Pydantic request/response schemas
│   ├── db.py           # Database session and connection
│   └── config.py       # Settings from environment variables
├── tests/
└── requirements.txt
```

- Routes delegate to services — keep route handlers thin
- Use Pydantic schemas for all request/response shapes
- Database config and secrets via environment variables (never hardcoded)

### Testing requirements

**When adding new API endpoints:**
- Write tests for all new routes (happy path + error cases)
- Test coverage should include: successful requests, validation errors, authentication/authorization, edge cases
- Use `pytest` with fixtures in `conftest.py` for test setup
- Place tests in `tests/` directory with filename matching the module (e.g., `test_auth.py` for `app/routes/auth.py`)
- Run tests before committing: `uv run pytest`

---

## Key Domain Models

| Model | Description |
|-------|-------------|
| `User` | Profile, photos, preferences |
| `Like` | Swipe left/right records |
| `Match` | Created when two users like each other |
| `Message` | Chat messages between matched users |

---

## Available Skills

Skills live in `.claude/skills/` and are invoked with `/skill-name [args]`.

### ReactJS — `ui/`

| Skill | Usage | Description |
|-------|-------|-------------|
| `/reactjs/component` | `/reactjs/component UserCard` | Component + test + index file |
| `/reactjs/hook` | `/reactjs/hook Auth manages login state` | Custom hook + test |
| `/reactjs/page` | `/reactjs/page Dashboard /dashboard` | Route page + register in App.tsx |
| `/reactjs/api` | `/reactjs/api User get create update delete` | Typed Axios API functions |
| `/reactjs/review` | `/reactjs/review ui/src/components/Foo.tsx` | Code review for bugs & best practices |

### FastAPI — `api/`

| Skill | Usage | Description |
|-------|-------|-------------|
| `/fastapi/schema` | `/fastapi/schema User name:str email:str` | Pydantic v2 request/response schemas |
| `/fastapi/model` | `/fastapi/model User email:str age:int` | SQLAlchemy ORM model |
| `/fastapi/migration` | `/fastapi/migration create add_users_table` | Alembic migration management |
| `/fastapi/service` | `/fastapi/service User CRUD logic` | Service layer + tests |
| `/fastapi/route` | `/fastapi/route User all` | FastAPI router + endpoints |
| `/fastapi/repository` | `/fastapi/repository User find_by_email find_active` | Repository pattern data access layer |
| `/fastapi/unittest` | `/fastapi/unittest User service` | pytest unit tests for route/service/repository |
| `/fastapi/cache-mixin` | `/fastapi/cache-mixin User 300 find_by_id` | Async Redis caching mixin for a service |
| `/fastapi/cache` | `/fastapi/cache profile 300 get_by_id` | Function-level `@cached` decorator + invalidation helpers |
| `/fastapi/review` | `/fastapi/review api/app/routes/users.py` | Code review for bugs & best practices |

### Docker

| Skill | Usage | Description |
|-------|-------|-------------|
| `/docker/image` | `/docker/image ui` | Optimized Dockerfile + nginx config for UI |
| `/docker/image` | `/docker/image api` | Optimized multi-stage Dockerfile for FastAPI |
| `/docker/image` | `/docker/image both` | Both Dockerfiles + docker-compose.yml |

### Recommended order when adding a new feature
1. `/fastapi/schema` → define data shape
2. `/fastapi/model` → create DB model
3. `/fastapi/migration` → generate migration
4. `/fastapi/repository` → data access layer
5. `/fastapi/cache-mixin` → add Redis caching to the service
6. `/fastapi/service` → business logic
7. `/fastapi/route` → API endpoints
8. `/fastapi/unittest` → tests for each layer
9. `/reactjs/api` → frontend API functions
10. `/reactjs/hook` → data fetching hook
11. `/reactjs/component` → UI component
12. `/reactjs/page` → route page
