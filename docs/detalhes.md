<h1 align="center">Detalhes Técnicos — HelpDeskAPI</h1>

<p align="center">Idioma: <a href="details.md">English</a> · <strong>Português (BR)</strong></p>

---

## Sumário

[Comandos Alembic](#comandos-alembic-migrações) · [Variáveis de ambiente completas](#variáveis-de-ambiente-completas) · [Testes](#testes) · [Exemplos completos de API](#exemplos-completos-de-api-curl) · [Estrutura do projeto](#estrutura-do-projeto) · [Decisões técnicas](#decisões-técnicas-adr-leve) · [Qualidade](#qualidade) · [Nota do frontend](#nota-do-frontend) · [CI e Docker](#ci-e-docker)

---

## Comandos Alembic (migrações)

Execute na raiz do repositório (`alembic.ini` adiciona `src` ao path):

| Comando | Descrição |
|---------|-----------|
| `alembic upgrade head` | Aplica as migrações pendentes |
| `alembic current` | Mostra a revisão aplicada |
| `alembic history` | Lista o histórico de migrações |
| `alembic revision --autogenerate -m "descricao"` | Cria nova revisão a partir dos modelos |
| `alembic downgrade -1` | Desfaz a última migração |

Cadeia de migrações: `8f74bde2df8e` (usuarios + chamados) → `b1e2c3d4e5f6` (versao_token) → `c2f3d4e5f6a7` (categorias) → `d3f4e5a6b7c8` (categoria no chamado) → `e4f5a6b7c8d9` (comentários + histórico).

A migração `categoria no chamado` preenche chamados existentes com uma categoria ativa “Geral” antes de tornar `id_categoria` `NOT NULL`; exige o modo online de migração.

**Resetar o banco local:**
```sql
DROP DATABASE helpdesk;
CREATE DATABASE helpdesk CHARACTER SET utf8mb4;
```
Depois: `alembic upgrade head`

---

## Variáveis de ambiente completas

O `.env` é lido da raiz do repositório e ignorado pelo Git.

| Variável | Default | Obrigatória? | Uso |
|----------|---------|--------------|-----|
| `DATABASE_URL` | — | Sim | Conexão MySQL (`mysql+pymysql://usuario:senha@host:3306/banco?charset=utf8mb4`) |
| `SECRET_KEY` | — | Sim | Assinatura JWT; mínimo de 32 bytes |
| `ALGORITHM` | `HS256` | Não | Algoritmo dos tokens (somente `HS256`) |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Não | Validade do token de acesso (inteiro positivo) |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Não | Validade do token de renovação (inteiro positivo) |
| `CORS_ORIGINS` | `http://localhost:8800,https://moisesmayyer.github.io` | Não | Lida nas configurações, mas **sem middleware** — CORS não está habilitado |
| `TEST_DATABASE_URL` | `DATABASE_URL` | Não | Servidor MySQL usado pelos testes para criar um banco temporário |
| `VITE_API_BASE` | `/api` | Não | Caminho-base da API no frontend (build/execução) |
| `HELPDESK_API_ALVO` | `http://127.0.0.1:8000` | Não | Destino do proxy `/api` do Vite |

> Gere a `SECRET_KEY` com: `python -c "import secrets; print(secrets.token_hex(32))"`
>
> **Nunca commite** o `.env`, a `SECRET_KEY` ou senhas de banco. O `docker-compose.yml` usa credenciais descartáveis apenas para desenvolvimento local.

---

## Testes

A suíte roda contra um **MySQL real** em quase todos os testes. O `conftest.py` cria um banco temporário (`test_helpdesk_<uuid>`) a partir de `TEST_DATABASE_URL` (ou `DATABASE_URL`) e o remove ao final, portanto o usuário precisa de permissão de `CREATE DATABASE` / `DROP DATABASE`. A exceção é o `test_chamados.py`: seus testes de fluxo do chamado rodam em um fixture SQLite em memória (com `PRAGMA foreign_keys=ON`), enquanto o teste de `assumir` concorrente usa o MySQL real.

```bash
# 1. Instalar o pacote e as dependências de teste (Python 3.11+)
pip install ".[test]"

# 2. Apontar para um servidor MySQL (root ou usuário com permissão de criar bancos)
export DATABASE_URL="mysql+pymysql://root:senha@127.0.0.1:3306/mysql?charset=utf8mb4"
export TEST_DATABASE_URL="$DATABASE_URL"
export SECRET_KEY="ci-only-test-secret-key-at-least-32-bytes"

# 3. Executar
python -m pytest
```

Áreas cobertas: autenticação e revogação de tokens (`test_auth.py`), usuários e guarda do último admin (`test_usuario.py`), categorias (`test_categoria.py`), fluxo completo do chamado, filtros, comentários e concorrência de `assumir` (`test_chamados.py`), bootstrap de admin e lock (`test_inicializacao_admin.py`), migração de categoria upgrade/downgrade (`test_migracao_categoria.py`), rate limit (`test_rate_limit.py`) e `GET /` (`test_main.py`).

São 8 arquivos de teste com 53 funções de teste (124 casos após parametrização).

---

## Exemplos completos de API (curl)

### Bootstrap e autenticação
```bash
# 1. Criar o primeiro administrador (somente enquanto o banco não tem usuários)
curl -X POST http://localhost:8000/usuario/inicializar-admin \
  -H "Content-Type: application/json" \
  -d '{"nome": "Ana", "email": "ana@email.com", "senha": "senha123"}'

# 2. Login (form-urlencoded, padrão OAuth2; username = e-mail)
curl -X POST http://localhost:8000/auth/login \
  -d "username=ana@email.com&password=senha123"

# 3. Refresh (retorna apenas um novo token de acesso; o refresh NÃO é rotacionado)
curl -X POST http://localhost:8000/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "cole-o-refresh-token-aqui"}'
```

### Administração (token de admin)
```bash
ADMIN="cole-o-token-de-acesso-do-admin-aqui"

# Criar categoria
curl -X POST http://localhost:8000/categoria \
  -H "Authorization: Bearer $ADMIN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Rede"}'

# Criar funcionário (sempre nasce como funcionario)
curl -X POST http://localhost:8000/usuario \
  -H "Authorization: Bearer $ADMIN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Bruno", "email": "bruno@email.com", "senha": "senha123"}'

# Promover Bruno a técnico (id 2)
curl -X PUT http://localhost:8000/usuario/2 \
  -H "Authorization: Bearer $ADMIN" \
  -H "Content-Type: application/json" \
  -d '{"tipo": "tecnico"}'

# Listar usuários, renomear categoria, desativar usuário, ler histórico
curl http://localhost:8000/usuario -H "Authorization: Bearer $ADMIN"
curl -X PUT http://localhost:8000/categoria/1 \
  -H "Authorization: Bearer $ADMIN" -H "Content-Type: application/json" -d '{"nome": "Infra"}'
curl -X DELETE http://localhost:8000/usuario/3 -H "Authorization: Bearer $ADMIN"
curl http://localhost:8000/chamados/1/historico -H "Authorization: Bearer $ADMIN"
```

### Fluxo do chamado
```bash
# Funcionário abre um chamado
EMP="cole-o-token-de-acesso-do-funcionario-aqui"
curl -X POST http://localhost:8000/chamados \
  -H "Authorization: Bearer $EMP" \
  -H "Content-Type: application/json" \
  -d '{"titulo": "Sem internet", "descricao": "Não conecta desde as 9h", "id_categoria": 1}'

# Técnico assume o chamado (aberto + sem técnico → em_andamento)
TEC="cole-o-token-de-acesso-do-tecnico-aqui"
curl -X POST http://localhost:8000/chamados/1/assumir \
  -H "Authorization: Bearer $TEC"

# Classificar prioridade e trocar categoria (chamado não fechado)
curl -X PUT http://localhost:8000/chamados/1/prioridade \
  -H "Authorization: Bearer $TEC" -H "Content-Type: application/json" -d '{"prioridade": "alta"}'
curl -X PUT http://localhost:8000/chamados/1/categoria \
  -H "Authorization: Bearer $TEC" -H "Content-Type: application/json" -d '{"id_categoria": 2}'

# Comentários internos (técnicos criam; técnicos e admins leem)
curl -X POST http://localhost:8000/chamados/1/comentarios \
  -H "Authorization: Bearer $TEC" -H "Content-Type: application/json" -d '{"conteudo": "Switch reiniciado"}'
curl http://localhost:8000/chamados/1/comentarios -H "Authorization: Bearer $TEC"

# Aguardar resposta do usuário e retomar
curl -X POST http://localhost:8000/chamados/1/aguardar-resposta -H "Authorization: Bearer $TEC"
curl -X POST http://localhost:8000/chamados/1/retomar -H "Authorization: Bearer $TEC"

# Registrar a solução (em_andamento → resolvido)
curl -X POST http://localhost:8000/chamados/1/resolver \
  -H "Authorization: Bearer $TEC" -H "Content-Type: application/json" \
  -d '{"resolucao": "Cabo substituído; conexão restabelecida"}'

# Solicitante consulta a solução e fecha o chamado
curl http://localhost:8000/chamados/1/resolucao -H "Authorization: Bearer $EMP"
curl -X POST http://localhost:8000/chamados/1/fechar -H "Authorization: Bearer $EMP"
```

### Devolução, redistribuição e listagem
```bash
# Solicitante devolve o chamado para atendimento (resolvido → em_andamento, mesmo técnico)
curl -X POST http://localhost:8000/chamados/1/devolver \
  -H "Authorization: Bearer $EMP" -H "Content-Type: application/json" \
  -d '{"motivo": "A internet caiu novamente"}'

# Admin redistribui um chamado atribuído e não fechado para outro técnico ativo
curl -X PUT http://localhost:8000/chamados/1/responsavel \
  -H "Authorization: Bearer $ADMIN" -H "Content-Type: application/json" \
  -d '{"id_tecnico": 4}'

# Fila: chamados abertos sem técnico, mais recentes primeiro
curl "http://localhost:8000/chamados?status=aberto&sem_tecnico=true&limite=20&deslocamento=0" \
  -H "Authorization: Bearer $TEC"

# Filtros e ordenação
curl "http://localhost:8000/chamados?prioridade=alta&ordem=prioridade&direcao=asc" \
  -H "Authorization: Bearer $TEC"

# Atualizar o próprio perfil (contas são desativadas apenas por um admin)
curl -X PUT http://localhost:8000/usuario/me \
  -H "Authorization: Bearer $EMP" -H "Content-Type: application/json" \
  -d '{"nome": "Bruno Silva"}'
```

### Frontend local
Mantenha os containers rodando e, em outro terminal:
```bash
cd frontend
npm install
npm run dev
```
Abra **http://localhost:5173**. O Vite encaminha `/api` para `http://127.0.0.1:8000` (altere com `HELPDESK_API_ALVO`). A API não tem middleware de CORS, então o frontend precisa passar por esse proxy. Módulos ES exigem HTTP; `file://` não funciona.

---

## Estrutura do projeto

```text
HelpDeskAPI/
├── alembic/
│   ├── env.py                   # usa engine/Base da app; URL vem de DATABASE_URL
│   ├── script.py.mako
│   └── versions/                # 5 revisões
├── src/app/
│   ├── main.py                  # FastAPI, middleware de rate limit, routers, GET /
│   ├── dados/
│   │   ├── config.py            # pydantic-settings (.env na raiz do repo)
│   │   ├── database.py          # Base, engine, SessionLocal
│   │   ├── dependencies.py      # get_db, verificação JWT, usuário atual, guardas
│   │   ├── perfis.py            # enum PerfilUsuario
│   │   ├── rate_limit.py        # Limiter slowapi + limites
│   │   └── models/              # usuario, chamados (+enums), categoria,
│   │                            # comentario_interno, historico_chamado
│   ├── rotas/
│   │   ├── rota_auth.py         # /auth/login, /auth/refresh
│   │   ├── rota_usuario.py      # /usuario/*
│   │   ├── rota_categoria.py    # /categoria/*
│   │   ├── rota_chamados.py     # /chamados/* (regras de negócio do chamado)
│   │   └── validacao.py         # APIRoute customizada que sanitiza erros 422
│   └── schemas/                 # schemas Pydantic
├── tests/                       # conftest + 8 arquivos de teste
├── frontend/
│   ├── index.html               # ponto de entrada (carrega js/app.js)
│   ├── package.json             # Vite 8 (dev/build opcional)
│   ├── vite.config.js           # base "./", proxy /api
│   ├── assets/                  # ilustração SVG, fonte Inter
│   ├── public/licencas/         # licença OFL da Inter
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

## Decisões técnicas (ADR leve)

| Tema | Decisão | Motivo |
|------|---------|--------|
| Hash de senha | Argon2 via `pwdlib` | Hash moderno recomendado; `passlib` depende de `crypt` (removido no Python 3.13) |
| JWT | `PyJWT` (HS256) com claims `sub`, `tipo` e `versao` | `tipo` impede usar refresh como access (e vice-versa); `versao` permite revogação em massa sem tabela de tokens |
| Revogação | `usuarios.versao_token` incrementado na troca de senha e na desativação | Invalida todos os tokens do usuário sem armazená-los; reativação não restaura tokens antigos |
| Autorização | `404` quando funcionário pede chamado de outro usuário; `403` para perfil/relação inadequados | Evita revelar a existência de chamados de outros usuários |
| Concorrência na fila | `SELECT ... FOR UPDATE` na linha do chamado ao assumir; validação de status dentro da transação | Dois técnicos não assumem o mesmo chamado; o perdedor recebe `409` |
| Bootstrap de admin | Rota pública apenas com banco vazio; lock nomeado do MySQL `GET_LOCK` | Impede criar dois admins em requisições concorrentes; exige dialeto MySQL |
| Guarda do último admin | Impede rebaixar ou desativar o último administrador ativo | Garante ao menos um admin ativo para gerenciar o sistema |
| Exclusão | Exclusão lógica (`ativo = false`) em usuários e categorias | Preserva integridade dos chamados e do histórico; categorias inativas continuam nos chamados existentes |
| Migração de categoria | Preenchimento com categoria ativa “Geral” antes do `NOT NULL` | Permite adicionar a categoria obrigatória em banco que já tem chamados |
| Validação de dados | Pydantic `extra="forbid"`, atualização parcial exige ao menos um campo e rejeita campos enviados como nulos, limites em bytes UTF-8 para TEXT | Rejeita payloads ambíguos e protege os limites das colunas MySQL; oculta entrada nos erros de validação |
| Datas | `DATETIME` UTC sem fuso; strings ISO sem offset | `DATETIME` do MySQL não guarda fuso; comparação e serialização consistentes |
| Rate limit | slowapi em memória, chave por IP + endpoint | Simples para uso local; limites separados para login (10/min) e listagem (240/min) |
| CORS | Sem `CORSMiddleware`; `CORS_ORIGINS` existe apenas nas configurações | O frontend é servido pelo proxy do Vite (mesma origem); escopo local |
| Atalho de desenvolvimento | `PATCH /usuario/admin` permite autopromoção | Conveniência para desenvolvimento local; alertado no README |
| Local da regra de negócio | Regras nos módulos de rota (`rota_chamados.py`), sem camada de serviço/repositório | Mantém o projeto pequeno; o custo é um arquivo de rota extenso |
| Sessão no frontend | Token de acesso apenas em memória; refresh automático single-flight | Sem `localStorage`/cookies; recarregar exige login; evita armazenar credenciais |

---

## Qualidade

- **Backend:** `pytest` + `TestClient` — majoritariamente em MySQL real, com fixture SQLite em memória nos testes de fluxo de `test_chamados.py` — 8 arquivos, 53 funções de teste (124 casos parametrizados) cobrindo autenticação, revogação de tokens, usuários, guarda do último admin, categorias, ciclo do chamado, filtros, comentários, concorrência de `assumir`, lock do bootstrap de admin, migração de categoria e rate limits.
- **CI:** GitHub Actions (`.github/workflows/tests.yml`) em todo push e pull request — serviço MySQL 8.4 + Python 3.11, instala `".[test]"` e executa `python -m pytest`.
- **Lint / type check / cobertura:** não configurados no repositório.
- **Frontend:** sem testes automatizados; escrito em módulos ES sem framework. As permissões da interface espelham as regras do backend, mas a API continua sendo a autoridade.

---

## Nota do frontend

- HTML/CSS/JS puro (módulos ES) com roteamento por hash: `#/entrar`, `#/solicitar-acesso`, `#/chamados`, `#/fila`, `#/atendimento`, `#/chamados/novo`, `#/chamados/{id}`, `#/conta`, `#/usuarios`, `#/categorias`
- A sessão vive **em memória**: recarregar a página perde o login; o token de acesso é renovado automaticamente no `401` com single-flight, e respostas `429` respeitam `Retry-After`
- Requisições via `fetch`, `Accept: application/json`, `cache: "no-store"`, `redirect: "error"`; textos inseridos via API do DOM (sem `innerHTML`)
- Menu e visibilidade de ações por perfil definidos em `permissoes.js`; a API valida cada permissão de forma independente
- Interface somente em português (pt-BR); diálogos acessíveis, gestão de foco, skip link e layout responsivo
- O frontend não tem cadastro de usuários — a tela “Solicite uma conta” é apenas informativa

---

## CI e Docker

### CI (GitHub Actions)
- Workflow: `.github/workflows/tests.yml` — nome `Testes`
- Disparo: `push` e `pull_request`
- Serviço: MySQL 8.4 (`MYSQL_ROOT_PASSWORD=test-password`, `MYSQL_ROOT_HOST=%`)
- Ambiente: `DATABASE_URL` e `TEST_DATABASE_URL` apontando para o banco `mysql` do serviço; `SECRET_KEY` exclusiva do CI
- Passos: checkout, Python 3.11 com cache de pip, `pip install ".[test]"`, `python -m pytest`

### Dockerfile
- Base: `python:3.11-slim`; executa como root
- Copia `pyproject.toml` e `src`, instala o pacote, depois copia `alembic.ini` e `alembic/`
- `EXPOSE 8000`; comando executa `alembic upgrade head` antes de iniciar o Uvicorn (`host 0.0.0.0`, porta 8000)
- O frontend não é copiado para a imagem

### docker-compose.yml
- Serviços: `db` (MySQL 8.4, healthcheck, volume `dados_mysql`, porta não publicada) e `api` (build do Dockerfile, `depends_on` db saudável, porta `8000:8000`)
- Credenciais locais e `SECRET_KEY` são valores descartáveis de desenvolvimento

### Deploy
- **Nenhum deploy está configurado.** O projeto é destinado a uso local; não há workflow de publicação, configuração de hospedagem nem bootstrap de produção sem o atalho de desenvolvimento.

> **Nota:** a API não tem `CORSMiddleware`; em ambientes parecidos com produção, o frontend precisaria de um proxy same-origin para `/api`.
