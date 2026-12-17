<h1 align="center">Technical Details — HelpDeskAPI</h1>

<p align="center">Language: <strong>English</strong> · <a href="detalhes.md">Português (BR)</a></p>

---

## Table of Contents

[Alembic commands](#alembic-commands-migrations) · [Full environment variables](#full-environment-variables) · [Tests](#tests) · [Full API examples](#full-api-examples-curl) · [Project structure](#project-structure) · [Technical decisions](#technical-decisions-lightweight-adr) · [Quality](#quality) · [Frontend note](#frontend-note) · [CI and Docker](#ci-and-docker)

---

## Alembic commands (migrations)

Run from the repository root (`alembic.ini` adds `src` to the path):

| Command | Description |
|---------|-------------|
| `alembic upgrade head` | Applies pending migrations |
| `alembic current` | Shows the applied revision |
| `alembic history` | Lists the migration history |
| `alembic revision --autogenerate -m "descricao"` | Creates a new revision from the models |
| `alembic downgrade -1` | Rolls back the last migration |

Migration chain: `8f74bde2df8e` (usuarios + chamados) → `b1e2c3d4e5f6` (versao_token) → `c2f3d4e5f6a7` (categorias) → `d3f4e5a6b7c8` (categoria no chamado) → `e4f5a6b7c8d9` (comentários + histórico).

The `categoria no chamado` migration backfills existing tickets into an active “Geral” category before making `id_categoria` `NOT NULL`; it requires the online migration mode.

**Reset the local database:**
```sql
DROP DATABASE helpdesk;
CREATE DATABASE helpdesk CHARACTER SET utf8mb4;
```
Then: `alembic upgrade head`

---

## Full environment variables

`.env` is read from the repository root and ignored by Git.

| Variable | Default | Required? | Usage |
|----------|---------|-----------|-------|
| `DATABASE_URL` | — | Yes | MySQL connection (`mysql+pymysql://user:pass@host:3306/db?charset=utf8mb4`) |
| `SECRET_KEY` | — | Yes | JWT signing; at least 32 bytes |
| `ALGORITHM` | `HS256` | No | Token algorithm (only `HS256` accepted) |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | No | Access token lifetime (positive integer) |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | No | Refresh token lifetime (positive integer) |
| `CORS_ORIGINS` | `http://localhost:8800,https://moisesmayyer.github.io` | No | Parsed in settings but **not wired to any middleware** — no CORS is enabled |
| `TEST_DATABASE_URL` | `DATABASE_URL` | No | MySQL server used by tests to create a temporary database |
| `VITE_API_BASE` | `/api` | No | Frontend API base path (build/runtime) |
| `HELPDESK_API_ALVO` | `http://127.0.0.1:8000` | No | Target of the Vite `/api` proxy |

> Generate `SECRET_KEY` with: `python -c "import secrets; print(secrets.token_hex(32))"`
>
> **Never commit** the `.env` file, the `SECRET_KEY`, or database passwords. `docker-compose.yml` uses throwaway local credentials only.

---

## Tests

The suite runs against a **real MySQL** database for almost every test. `conftest.py` creates a temporary database (`test_helpdesk_<uuid>`) from `TEST_DATABASE_URL` (or `DATABASE_URL`) and drops it at the end, so the user needs `CREATE DATABASE` / `DROP DATABASE` permission. The exception is `test_chamados.py`: its ticket-flow tests run on an in-memory SQLite fixture (with `PRAGMA foreign_keys=ON`), while its concurrent `assumir` test uses the real MySQL database.

```bash
# 1. Install the package and test dependencies (Python 3.11+)
pip install ".[test]"

# 2. Point to a MySQL server (root or a user allowed to create databases)
export DATABASE_URL="mysql+pymysql://root:password@127.0.0.1:3306/mysql?charset=utf8mb4"
export TEST_DATABASE_URL="$DATABASE_URL"
export SECRET_KEY="ci-only-test-secret-key-at-least-32-bytes"

# 3. Run
python -m pytest
```

Coverage areas: authentication and token revocation (`test_auth.py`), users and last-admin guard (`test_usuario.py`), categories (`test_categoria.py`), full ticket flow, filters, comments and concurrent `assumir` (`test_chamados.py`), admin bootstrap and lock (`test_inicializacao_admin.py`), category migration upgrade/downgrade (`test_migracao_categoria.py`), rate limits (`test_rate_limit.py`) and `GET /` (`test_main.py`).

There are 8 test files with 53 test functions (124 cases once parametrized).

---

## Full API examples (curl)

### Bootstrap and authentication
```bash
# 1. Create the first administrator (only while the database has no users)
curl -X POST http://localhost:8000/usuario/inicializar-admin \
  -H "Content-Type: application/json" \
  -d '{"nome": "Ana", "email": "ana@email.com", "senha": "senha123"}'

# 2. Login (form-urlencoded, OAuth2 standard; username = e-mail)
curl -X POST http://localhost:8000/auth/login \
  -d "username=ana@email.com&password=senha123"

# 3. Refresh (returns only a new access token; the refresh token is NOT rotated)
curl -X POST http://localhost:8000/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "paste-the-refresh-token"}'
```

### Administration (admin token)
```bash
ADMIN="paste-the-admin-access-token-here"

# Create a category
curl -X POST http://localhost:8000/categoria \
  -H "Authorization: Bearer $ADMIN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Rede"}'

# Create an employee (always starts as funcionario)
curl -X POST http://localhost:8000/usuario \
  -H "Authorization: Bearer $ADMIN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Bruno", "email": "bruno@email.com", "senha": "senha123"}'

# Promote Bruno to tecnico (id 2)
curl -X PUT http://localhost:8000/usuario/2 \
  -H "Authorization: Bearer $ADMIN" \
  -H "Content-Type: application/json" \
  -d '{"tipo": "tecnico"}'

# List users, rename a category, deactivate a user, read the history
curl http://localhost:8000/usuario -H "Authorization: Bearer $ADMIN"
curl -X PUT http://localhost:8000/categoria/1 \
  -H "Authorization: Bearer $ADMIN" -H "Content-Type: application/json" -d '{"nome": "Infra"}'
curl -X DELETE http://localhost:8000/usuario/3 -H "Authorization: Bearer $ADMIN"
curl http://localhost:8000/chamados/1/historico -H "Authorization: Bearer $ADMIN"
```

### Ticket flow
```bash
# Employee opens a ticket
EMP="paste-the-employee-access-token-here"
curl -X POST http://localhost:8000/chamados \
  -H "Authorization: Bearer $EMP" \
  -H "Content-Type: application/json" \
  -d '{"titulo": "Sem internet", "descricao": "Não conecta desde as 9h", "id_categoria": 1}'

# Technician takes the ticket (aberto + no technician → em_andamento)
TEC="paste-the-technician-access-token-here"
curl -X POST http://localhost:8000/chamados/1/assumir \
  -H "Authorization: Bearer $TEC"

# Classify priority and change category (not closed)
curl -X PUT http://localhost:8000/chamados/1/prioridade \
  -H "Authorization: Bearer $TEC" -H "Content-Type: application/json" -d '{"prioridade": "alta"}'
curl -X PUT http://localhost:8000/chamados/1/categoria \
  -H "Authorization: Bearer $TEC" -H "Content-Type: application/json" -d '{"id_categoria": 2}'

# Internal comments (technicians create; technicians and admins read)
curl -X POST http://localhost:8000/chamados/1/comentarios \
  -H "Authorization: Bearer $TEC" -H "Content-Type: application/json" -d '{"conteudo": "Switch reiniciado"}'
curl http://localhost:8000/chamados/1/comentarios -H "Authorization: Bearer $TEC"

# Wait for user response and resume
curl -X POST http://localhost:8000/chamados/1/aguardar-resposta -H "Authorization: Bearer $TEC"
curl -X POST http://localhost:8000/chamados/1/retomar -H "Authorization: Bearer $TEC"

# Record the solution (em_andamento → resolvido)
curl -X POST http://localhost:8000/chamados/1/resolver \
  -H "Authorization: Bearer $TEC" -H "Content-Type: application/json" \
  -d '{"resolucao": "Cabo substituído; conexão restabelecida"}'

# Requester checks the solution and closes the ticket
curl http://localhost:8000/chamados/1/resolucao -H "Authorization: Bearer $EMP"
curl -X POST http://localhost:8000/chamados/1/fechar -H "Authorization: Bearer $EMP"
```

### Return, reassignment and listing
```bash
# Requester returns the ticket for service (resolvido → em_andamento, same technician)
curl -X POST http://localhost:8000/chamados/1/devolver \
  -H "Authorization: Bearer $EMP" -H "Content-Type: application/json" \
  -d '{"motivo": "A internet caiu novamente"}'

# Admin reassigns an assigned, non-closed ticket to another active technician
curl -X PUT http://localhost:8000/chamados/1/responsavel \
  -H "Authorization: Bearer $ADMIN" -H "Content-Type: application/json" \
  -d '{"id_tecnico": 4}'

# Queue listing: open tickets with no technician, newest first
curl "http://localhost:8000/chamados?status=aberto&sem_tecnico=true&limite=20&deslocamento=0" \
  -H "Authorization: Bearer $TEC"

# Filters and sorting
curl "http://localhost:8000/chamados?prioridade=alta&ordem=prioridade&direcao=asc" \
  -H "Authorization: Bearer $TEC"

# Update own profile (accounts are deactivated only by an admin)
curl -X PUT http://localhost:8000/usuario/me \
  -H "Authorization: Bearer $EMP" -H "Content-Type: application/json" \
  -d '{"nome": "Bruno Silva"}'
```

### Local frontend
Keep the containers running and, in another terminal:
```bash
cd frontend
npm install
npm run dev
```
Open **http://localhost:5173**. Vite proxies `/api` to `http://127.0.0.1:8000` (override with `HELPDESK_API_ALVO`). The API has no CORS middleware, so the frontend must go through this proxy. ES modules require HTTP; `file://` does not work.

---

## Project structure

```text
HelpDeskAPI/
├── alembic/
│   ├── env.py                   # uses app engine/Base; URL comes from DATABASE_URL
│   ├── script.py.mako
│   └── versions/                # 5 revisions
├── src/app/
│   ├── main.py                  # FastAPI, rate-limit middleware, routers, GET /
│   ├── dados/
│   │   ├── config.py            # pydantic-settings (.env at repo root)
│   │   ├── database.py          # Base, engine, SessionLocal
│   │   ├── dependencies.py      # get_db, JWT verification, current user, guards
│   │   ├── perfis.py            # PerfilUsuario enum
│   │   ├── rate_limit.py        # slowapi Limiter + limits
│   │   └── models/              # usuario, chamados (+enums), categoria,
│   │                            # comentario_interno, historico_chamado
│   ├── rotas/
│   │   ├── rota_auth.py         # /auth/login, /auth/refresh
│   │   ├── rota_usuario.py      # /usuario/*
│   │   ├── rota_categoria.py    # /categoria/*
│   │   ├── rota_chamados.py     # /chamados/* (ticket business rules)
│   │   └── validacao.py         # custom APIRoute sanitizing 422 errors
│   └── schemas/                 # Pydantic schemas
├── tests/                       # conftest + 8 test files
├── frontend/
│   ├── index.html               # entry point (loads js/app.js)
│   ├── package.json             # Vite 8 (optional dev/build)
│   ├── vite.config.js           # base "./", /api proxy
│   ├── assets/                  # SVG illustration, Inter font
│   ├── public/licencas/         # Inter OFL license
│   ├── css/                     # tokens, base, interface, login, chamados
│   └── js/                      # api, servicos, app, barra, login,
│                                # chamados, gestao, permissoes, ui
├── docs/                        # README.pt-BR.md, details.md, detalhes.md
├── .github/workflows/tests.yml
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
├── pyproject.toml
├── .env.example
└── LICENSE
```

---

## Technical decisions (lightweight ADR)

| Topic | Decision | Rationale |
|-------|----------|-----------|
| Password hashing | Argon2 via `pwdlib` | Recommended modern hasher; `passlib` depends on `crypt` (removed in Python 3.13) |
| JWT | `PyJWT` (HS256) with `sub`, `tipo` and `versao` claims | `tipo` prevents using a refresh token as access (and vice versa); `versao` enables mass revocation without a token table |
| Revocation | `usuarios.versao_token` incremented on password change and deactivation | Invalidates all tokens of the user without storing them; reactivation does not restore old tokens |
| Authorization | `404` when an employee requests another user's ticket; `403` for wrong profile/relation | Avoids disclosing the existence of tickets belonging to other users |
| Concurrency on the queue | `SELECT ... FOR UPDATE` on the ticket row when taking it; unique status check inside the transaction | Two technicians cannot claim the same ticket; the loser gets `409` |
| Admin bootstrap | Public route only while the database is empty; MySQL named lock `GET_LOCK` | Prevents two admins being created by concurrent requests; requires MySQL dialect |
| Last-admin guard | Block demoting or deactivating the last active administrator | Keeps at least one active admin able to manage the system |
| Deletion | Soft delete (`ativo = false`) on users and categories | Preserves ticket and history integrity; inactive categories remain on existing tickets |
| Category migration | Backfill with an active “Geral” category before `NOT NULL` | Allows adding the mandatory category to a database that already has tickets |
| Data validation | Pydantic `extra="forbid"`, partial updates require at least one field and reject fields sent as null, UTF-8 byte limits for TEXT | Rejects ambiguous payloads and protects MySQL column limits; hides input in validation errors |
| Dates | UTC naive `DATETIME`, ISO strings without offset | MySQL `DATETIME` has no timezone; consistent comparison and serialization |
| Rate limit | slowapi in-memory, key by IP + endpoint | Simple for local use; limits login (10/min) and listing (240/min) separately |
| CORS | No `CORSMiddleware`; `CORS_ORIGINS` exists only in settings | Frontend is served through the Vite proxy (same origin); local-only scope |
| Dev shortcut | `PATCH /usuario/admin` allows self-promotion | Convenience for local development; warned against in the README |
| Business logic location | Rules in route modules (`rota_chamados.py`), no service/repository layer | Keeps the project small; the trade-off is a large route file |
| Frontend session | Access token in memory only; automatic refresh single-flight | No `localStorage`/cookies; reload requires login; avoids persistent credential storage |

---

## Quality

- **Backend:** `pytest` + `TestClient` — mostly on a real MySQL, with an in-memory SQLite fixture for the ticket-flow tests in `test_chamados.py` — 8 files, 53 test functions (124 parametrized cases) covering authentication, token revocation, users, last-admin guard, categories, ticket lifecycle, filters, comments, concurrency on `assumir`, admin bootstrap lock, category migration and rate limits.
- **CI:** GitHub Actions (`.github/workflows/tests.yml`) on every push and pull request — MySQL 8.4 service + Python 3.11, installs `".[test]"` and runs `python -m pytest`.
- **Lint / type check / coverage:** not configured in the repository.
- **Frontend:** no automated tests; written in ES modules without a framework. UI permissions mirror the backend rules, but the API remains the authority.

---

## Frontend note

- Vanilla HTML/CSS/JS (ES modules) with hash routing: `#/entrar`, `#/solicitar-acesso`, `#/chamados`, `#/fila`, `#/atendimento`, `#/chamados/novo`, `#/chamados/{id}`, `#/conta`, `#/usuarios`, `#/categorias`
- Session lives **in memory**: reloading the page loses the login; access token is refreshed automatically on `401` with single-flight, and `429` responses respect `Retry-After`
- Requests are built with `fetch`, `Accept: application/json`, `cache: "no-store"`, `redirect: "error"`; texts rendered via DOM APIs (no `innerHTML`)
- Role-based menu and action visibility defined in `permissoes.js`; the API validates every permission independently
- Interface in Portuguese (pt-BR) only; accessible dialogs, focus handling, skip link and mobile layout
- The frontend does not include user sign-up — the “Solicite uma conta” screen is informational only

---

## CI and Docker

### CI (GitHub Actions)
- Workflow: `.github/workflows/tests.yml` — name `Testes`
- Triggers: `push` and `pull_request`
- Service: MySQL 8.4 (`MYSQL_ROOT_PASSWORD=test-password`, `MYSQL_ROOT_HOST=%`)
- Environment: `DATABASE_URL` and `TEST_DATABASE_URL` pointing to the service's `mysql` database; `SECRET_KEY` of CI only
- Steps: checkout, Python 3.11 with pip cache, `pip install ".[test]"`, `python -m pytest`

### Dockerfile
- Base: `python:3.11-slim`; runs as root
- Copies `pyproject.toml` and `src`, installs the package, then copies `alembic.ini` and `alembic/`
- `EXPOSE 8000`; command runs `alembic upgrade head` before starting Uvicorn (`host 0.0.0.0`, port 8000)
- The frontend is not copied into the image

### docker-compose.yml
- Services: `db` (MySQL 8.4, healthcheck, volume `dados_mysql`, port not published) and `api` (built from Dockerfile, `depends_on` db healthy, port `8000:8000`)
- Local credentials and `SECRET_KEY` are throwaway values for development only

### Deployment
- **No deployment is configured.** The project is intended for local use; there is no deploy workflow, hosting config, or production bootstrap without the dev shortcut.

> **Note:** the API has no `CORSMiddleware`; in production-like setups the frontend would need a same-origin proxy for `/api`.
