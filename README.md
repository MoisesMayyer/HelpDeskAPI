<h1 align="center">HelpDesk API</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/SQLAlchemy-2.x-D71F00" alt="SQLAlchemy">
  <img src="https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Pydantic-2.x-E92063" alt="Pydantic">
  <img src="https://img.shields.io/badge/Alembic-1.13%2B-6BA81E" alt="Alembic">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
</p>

<p align="center">Language: <strong>English</strong> · <a href="docs/README.pt-BR.md">Português (BR)</a></p>

---

REST **multi-user** API for internal IT support tickets. Employees open and follow their own tickets; technicians take tickets from the queue and handle them; the requester confirms the solution or sends the ticket back. JWT login (30-min access token, 7-day refresh), access controlled by profile **and** by the user's relation to the ticket, vanilla HTML/CSS/JS frontend.

[Swagger](http://127.0.0.1:8000/docs) · [ReDoc](http://127.0.0.1:8000/redoc)

> [!WARNING]
> **Local use only.** The API ships a development shortcut (`PATCH /usuario/admin`) that lets any authenticated user promote themselves to administrator. Do not expose the service publicly without removing or protecting that route and reviewing how the first administrator is created.

## Table of Contents

[Overview](#overview) · [Features](#features) · [Access profiles](#access-profiles) · [Stack](#stack) · [Running locally](#running-locally) · [Usage](#usage) · [Endpoints](#endpoints) · [Business rules](#business-rules) · [Status codes](#status-codes) · [Data model](#data-model) · [Technical details](#technical-details)

## Overview

An internal help desk for a company. Each ticket has a title, description, category, priority and status: `aberto`, `em_andamento`, `aguardando_resposta`, `resolvido`, or `fechado`.

**Core focus: authorization by profile and by relation.** Access depends on the user's profile (`funcionario`, `tecnico`, `administrador`) **and** on whether the user is the requester or the assigned technician. Employees only see their own tickets; an administrative profile does not automatically inherit technician actions.

## Features

- **Authentication and permissions:** access and refresh JWT tokens, Argon2 password hashing, and access controlled by profile and the user's relation to the ticket.
- **Service queue:** technicians take available tickets, with protection against two technicians claiming the same ticket at the same time. Administrators can reassign tickets.
- **Ticket lifecycle:** the API validates every status change. The assigned technician records the solution; only the requester can close the ticket or send it back for service.
- **Queries and supervision:** listings with filters, sorting and pagination, internal comments and change history. Administrators manage users and categories and read the history.
- **Web interface:** frontend in `frontend/` to sign in, open and follow tickets, handle requests and manage accounts and categories according to the profile.

## Access profiles

| Profile | Description |
|---|---|
| Employee (`funcionario`) | Opens tickets and follows their own requests. |
| Technician (`tecnico`) | Browses the queue, takes tickets and handles the ones assigned to them. |
| Administrator (`administrador`) | Supervises service without automatically inheriting technician permissions. |

## Stack

| Layer | Technology |
|---|---|
| Language | Python 3.11+ |
| Framework | FastAPI 0.115+ + Uvicorn |
| ORM / database | SQLAlchemy 2 + MySQL 8.4 (PyMySQL) |
| Local environment | Docker Compose + MySQL 8.4 |
| Validation | Pydantic 2 + pydantic-settings |
| Migrations | Alembic 1.13+ |
| Authentication | PyJWT (HS256), pwdlib (Argon2), slowapi |
| Frontend | HTML5, CSS3, JavaScript (ES modules), optional Vite 8 |
| Tests | pytest + TestClient (mostly on a real MySQL) |
| CI | GitHub Actions (Python 3.11 + MySQL 8.4) |

## Running locally

Prerequisites: **Docker** with **Docker Compose** and Git. Docker Compose starts the API and the database only.

```bash
git clone https://github.com/MoisesMayyer/HelpDesk-api.git
cd HelpDesk-api
docker compose up --build
```

API at **http://localhost:8000** · Swagger at **http://localhost:8000/docs** · ReDoc at **http://localhost:8000/redoc**

Stop: `docker compose down` (data preserved in the `dados_mysql` volume).
Clean everything: `docker compose down -v`.

**Local frontend** (containers running):
```bash
cd frontend
npm install
npm run dev
```
Open the URL printed by Vite (default **http://localhost:5173**). The Vite dev server proxies `/api` to `http://127.0.0.1:8000`; override with `HELPDESK_API_ALVO`. The API has **no CORS middleware**, so the frontend must be served through this proxy (or another reverse proxy that maps `/api` to the API). ES modules require HTTP; `file://` does not work.

### Environment variables (summary)

| Variable | Default | Usage |
|---|---|---|
| `DATABASE_URL` | — | MySQL connection (required) |
| `SECRET_KEY` | — | JWT signing, at least 32 bytes (required) |
| `ALGORITHM` | `HS256` | Token algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Access token lifetime |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Refresh token lifetime |

> `.env` in the repository root holds secrets and is ignored by Git. **Never commit** the `SECRET_KEY`, the database password, or a real `.env`.

[Details: Alembic commands, tests, full variable list → `docs/details.md`](docs/details.md#alembic-commands-migrations)

## Usage

**Web interface:** there is no public sign-up. On the login screen, **Request an account** only informs the user to ask the company administrator; it does not send a request or create the account.

On a fresh installation:

1. Create the first administrator through the API using `POST /usuario/inicializar-admin` in Swagger. Send `nome`, `email` and `senha`; this route is available only while the database still has no users.
2. Sign in with the defined e-mail and password. The initial administrator is taken to the ticket list.
3. Open **Usuários** (Users) and create each person with name, e-mail and initial password. New accounts always start as **Funcionário** (Employee).
4. Grant technician or administrator access with **Editar acesso** (Edit access). Accounts can also be deactivated; deactivated accounts cannot sign in.
5. Open **Categorias** (Categories) and create at least one active category before opening tickets.

**Via API (curl):**

```bash
# 1. Create the first administrator (empty database only, 201)
curl -X POST http://localhost:8000/usuario/inicializar-admin \
  -H "Content-Type: application/json" \
  -d '{"nome": "Ana", "email": "ana@email.com", "senha": "senha123"}'

# 2. Login (form-urlencoded, OAuth2)
curl -X POST http://localhost:8000/auth/login \
  -d "username=ana@email.com&password=senha123"

# 3. Create a category (admin)
TOKEN="paste-the-access-token-here"
curl -X POST http://localhost:8000/categoria \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Rede"}'

# 4. Create an employee account (admin; always starts as funcionario)
curl -X POST http://localhost:8000/usuario \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Bruno", "email": "bruno@email.com", "senha": "senha123"}'

# 5. Open a ticket (as the employee)
curl -X POST http://localhost:8000/chamados \
  -H "Authorization: Bearer $EMPLOYEE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"titulo": "Sem internet", "descricao": "Não conecta desde as 9h", "id_categoria": 1}'
```

[Full examples: refresh, queue, comments, resolve, close, return, reassign, history → `docs/details.md`](docs/details.md#full-api-examples-curl)

## Endpoints

All routes require `Authorization: Bearer <access_token>` unless noted.

| Method | Route | Allowed | Description |
|---|---|---|---|
| `GET` | `/` | Public | Health check (`Hello World`) |
| `POST` | `/auth/login` | Public | Login (form-urlencoded; returns access + refresh) |
| `POST` | `/auth/refresh` | Refresh token in body | Issue a new access token |
| `POST` | `/usuario/inicializar-admin` | Public (empty database only) | Create the first administrator |
| `PATCH` | `/usuario/admin` | Any authenticated user | Dev shortcut: promote self to administrator |
| `GET` | `/usuario` | Admin | List users |
| `GET` | `/usuario/me` | Authenticated | Own profile |
| `PUT` | `/usuario/me` | Authenticated | Update own name, e-mail and/or password |
| `POST` | `/usuario` | Admin | Create account (always `funcionario`) |
| `GET` | `/usuario/{id}` | Admin | Get user by ID |
| `PUT` | `/usuario/{id}` | Admin | Change profile (`tipo`) and/or activation (`ativo`) |
| `DELETE` | `/usuario/{id}` | Admin | Deactivate account (soft delete) |
| `GET` | `/categoria` | Authenticated | List categories (`incluir_inativas=true` admin only) |
| `GET` | `/categoria/{id}` | Authenticated | Get category by ID |
| `POST` | `/categoria` | Admin | Create category |
| `PUT` | `/categoria/{id}` | Admin | Rename and/or activate/deactivate category |
| `DELETE` | `/categoria/{id}` | Admin | Deactivate category (soft delete) |
| `GET` | `/chamados` | Authenticated | List tickets (filters, sorting, pagination) |
| `GET` | `/chamados/{id}` | Authenticated (visibility rule) | Get ticket by ID |
| `POST` | `/chamados` | Authenticated | Open ticket (`aberto`, priority `nao_classificada`) |
| `PUT` | `/chamados/{id}/prioridade` | Technician | Classify priority (not closed) |
| `PUT` | `/chamados/{id}/categoria` | Technician | Change category (active category, not closed) |
| `POST` | `/chamados/{id}/assumir` | Technician | Take an open unassigned ticket |
| `POST` | `/chamados/{id}/aguardar-resposta` | Assigned technician | `em_andamento` → `aguardando_resposta` |
| `POST` | `/chamados/{id}/retomar` | Assigned technician | `aguardando_resposta` → `em_andamento` |
| `POST` | `/chamados/{id}/resolver` | Assigned technician | `em_andamento` → `resolvido` (with solution text) |
| `GET` | `/chamados/{id}/resolucao` | With ticket access | Get the last recorded solution |
| `POST` | `/chamados/{id}/fechar` | Requester | `resolvido` → `fechado` |
| `POST` | `/chamados/{id}/devolver` | Requester | `resolvido` → `em_andamento` (with reason) |
| `PUT` | `/chamados/{id}/responsavel` | Admin | Reassign an assigned, non-closed ticket |
| `POST` | `/chamados/{id}/comentarios` | Technician | Add internal comment |
| `GET` | `/chamados/{id}/comentarios` | Technician or admin | List internal comments |
| `GET` | `/chamados/{id}/historico` | Admin | List audit history |

Ticket listing accepts `status`, `prioridade`, `id_categoria`, `id_tecnico`, `sem_tecnico` (bool), `ordem` (`aberto_em`, `id`, `prioridade`, `status`), `direcao` (`asc`/`desc`), `limite` (1–100, default 20) and `deslocamento`. There is no total count in the response.

## Business rules

| Resource | Rule |
|---|---|
| Profile | `funcionario` sees only own tickets; `tecnico` and `administrador` see all |
| Ticket visibility | Accessing another user's ticket as `funcionario` → `404` |
| Ticket opening | Any authenticated user; title, description and an active category; requester comes from the token |
| Assignment | Technician takes an `aberto` ticket with no technician; row locked with `SELECT ... FOR UPDATE`, second attempt → `409` |
| Priority / category | Any technician may change them on non-closed tickets; requires an active category |
| Service actions | `aguardar-resposta`, `retomar`, `resolver` only by the assigned technician |
| Solution | Required text, recorded as a history event while `em_andamento` |
| Close / return | Only the requester, only while `resolvido`; `fechar` sets `concluido_em`, `devolver` requires a reason and keeps the same technician |
| Reassignment | Admin only; ticket must be assigned and not closed; target must be an active technician; status is unchanged |
| Closed ticket | Terminal: no priority, category, reassignment or further transitions |
| Internal comments | Only technicians create; technicians and administrators read; not visible to employees |
| History | Admins only; records opening, assignment, status, priority, category, solution, return, closing and reassignment with author, date, old and new values |
| Users | No public sign-up; admin creates accounts always as `funcionario`; deletion is logical (`ativo=false`) |
| Last admin | Cannot deactivate or demote the last active administrator → `409` |
| Categories | Deletion is logical; inactive categories cannot be used; hidden from non-admin (`404`), `incluir_inativas` admin only |
| Session | Access token 30 min; refresh 7 days and **not rotated**; password change or deactivation invalidates old tokens (`versao_token`) |
| Password | 8–128 characters, not only spaces, hashed with Argon2 |
| Rate limit | Default 120 req/min/IP; login 10/min; `GET /chamados` 240/min |

> [!CAUTION]
> The `PATCH /usuario/admin` route lets any authenticated user become an administrator. It exists as a development shortcut and must be removed or protected before any public exposure.

> [!NOTE]
> `POST /usuario/inicializar-admin` works only while the database has no users (inactive accounts count) and requires MySQL. Concurrent calls: one succeeds (`201`), the other returns `409`.

## Status codes

| Code | When it happens |
|---|---|
| `200` | Reads, login, refresh, updates, status actions, self-promotion |
| `201` | User, category, ticket and comment created; initial admin created |
| `204` | `DELETE` on users and categories (soft delete) |
| `401` | Missing/invalid/expired token; inactive or nonexistent user; stale token version; bad credentials |
| `403` | Insufficient profile; not the assigned technician or not the requester; `incluir_inativas` by non-admin |
| `404` | Record not found; employee accessing someone else's ticket; inactive category for non-admin |
| `409` | Duplicate e-mail; ticket already assigned; invalid status transition; closed ticket; last active admin; bootstrap with existing users |
| `422` | Pydantic validation error; inactive/nonexistent category on ticket; invalid technician; ID out of range |
| `429` | Rate limit exceeded (`Retry-After` header) |
| `503` | `inicializar-admin` on non-MySQL database, with no selected database, or with unavailable lock |

## Data model

```text
usuarios (1) ──< chamados        (requester, id_usuario)
usuarios (1) ──< chamados        (technician, id_tecnico, nullable)
usuarios (1) ──< comentarios_internos
usuarios (1) ──< historico_chamados
categorias (1) ──< chamados
chamados (1) ──< comentarios_internos
chamados (1) ──< historico_chamados
```

| Table | Main fields |
|---|---|
| `usuarios` | `id`, `nome`, `email` (unique), `senha_hash`, `versao_token`, `tipo` (`funcionario`/`tecnico`/`administrador`), `ativo` |
| `categorias` | `id`, `nome`, `ativo` |
| `chamados` | `id`, `id_usuario`, `id_tecnico`, `id_categoria`, `titulo`, `descricao`, `aberto_em`, `concluido_em`, `status`, `prioridade` |
| `comentarios_internos` | `id`, `id_chamado`, `id_usuario`, `conteudo`, `criado_em` |
| `historico_chamados` | `id`, `id_chamado`, `id_usuario`, `tipo`, `anterior`, `novo`, `criado_em` |

- Relationships are **1:N** with no ORM `relationship`; joins are done explicitly in the route queries
- `status` and `prioridade` (and `usuarios.tipo`) use MySQL enums; `prioridade` values: `nao_classificada`, `baixa`, `media`, `alta`, `critica`
- FKs have no `ON DELETE` clause (MySQL default); deletion is logical everywhere
- Dates are stored as UTC naive `DATETIME` and returned as ISO strings without offset
- `resolucao` is stored as a history event of type `resolucao`, not as a ticket column

## Technical details

Alembic commands, full variable list, tests, extensive curl examples, folder structure, architectural decisions (ADR), quality, frontend notes and CI:

→ **[`docs/details.md`](docs/details.md)**
