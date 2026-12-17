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

<p align="center">Idioma: <a href="../README.md">English</a> · <strong>Português (BR)</strong></p>

---

API REST **multi-usuário** para chamados de suporte técnico interno. Funcionários abrem e acompanham os próprios chamados; técnicos assumem chamados da fila e atendem; o solicitante confirma a solução ou devolve o chamado para atendimento. Login JWT (token de acesso de 30 min, renovação de 7 dias), acesso controlado pelo perfil **e** pela relação do usuário com o chamado, frontend em HTML/CSS/JS puro.

[Swagger](http://127.0.0.1:8000/docs) · [ReDoc](http://127.0.0.1:8000/redoc)

> [!WARNING]
> **Somente para uso local.** A API inclui um atalho de desenvolvimento (`PATCH /usuario/admin`) que permite a qualquer usuário autenticado se autopromover a administrador. Não exponha o serviço publicamente sem remover ou proteger essa rota e revisar a criação do primeiro administrador.

## Sumário

[Visão geral](#visão-geral) · [Funcionalidades](#funcionalidades) · [Perfis de acesso](#perfis-de-acesso) · [Stack](#stack) · [Como rodar localmente](#como-rodar-localmente) · [Como usar](#como-usar) · [Endpoints](#endpoints) · [Regras de negócio](#regras-de-negócio) · [Códigos de status](#códigos-de-status) · [Modelo de dados](#modelo-de-dados) · [Detalhes técnicos](#detalhes-técnicos)

## Visão geral

Suporte técnico interno de uma empresa. Cada chamado tem título, descrição, categoria, prioridade e status: `aberto`, `em_andamento`, `aguardando_resposta`, `resolvido` ou `fechado`.

**Foco principal: autorização por perfil e por relação.** O acesso depende do perfil do usuário (`funcionario`, `tecnico`, `administrador`) **e** de ele ser o solicitante ou o técnico responsável pelo chamado. Funcionários veem somente os próprios chamados; um perfil administrativo não herda automaticamente as ações de técnico.

## Funcionalidades

- **Autenticação e permissões:** tokens JWT de acesso e renovação, hash de senha com Argon2 e acesso controlado pelo perfil e pela relação do usuário com o chamado.
- **Fila de atendimento:** técnicos assumem chamados disponíveis, com proteção contra atribuição simultânea do mesmo chamado a dois técnicos. Administradores podem redistribuir atendimentos.
- **Ciclo do chamado:** a API valida todas as mudanças de status. O técnico responsável registra a solução; somente o solicitante pode fechar o chamado ou devolvê-lo para atendimento.
- **Consultas e supervisão:** listagem com filtros, ordenação e paginação, comentários internos e histórico de alterações. Administradores gerenciam usuários e categorias e consultam o histórico.
- **Interface web:** frontend em `frontend/` para entrar, abrir e acompanhar chamados, atender solicitações e administrar contas e categorias conforme o perfil.

## Perfis de acesso

| Perfil | Descrição |
|---|---|
| Funcionário (`funcionario`) | Abre chamados e acompanha as próprias solicitações. |
| Técnico (`tecnico`) | Consulta a fila, assume chamados e atende os que estão sob sua responsabilidade. |
| Administrador (`administrador`) | Supervisiona os atendimentos sem herdar automaticamente as permissões de técnico. |

## Stack

| Camada | Tecnologia |
|---|---|
| Linguagem | Python 3.11+ |
| Framework | FastAPI 0.115+ + Uvicorn |
| ORM / banco | SQLAlchemy 2 + MySQL 8.4 (PyMySQL) |
| Ambiente local | Docker Compose + MySQL 8.4 |
| Validação | Pydantic 2 + pydantic-settings |
| Migrações | Alembic 1.13+ |
| Autenticação | PyJWT (HS256), pwdlib (Argon2), slowapi |
| Frontend | HTML5, CSS3, JavaScript (módulos ES), Vite 8 opcional |
| Testes | pytest + TestClient (majoritariamente em MySQL real) |
| CI | GitHub Actions (Python 3.11 + MySQL 8.4) |

## Como rodar localmente

Pré-requisitos: **Docker** com **Docker Compose** e Git. O Docker Compose inicia somente a API e o banco.

```bash
git clone https://github.com/MoisesMayyer/HelpDesk-api.git
cd HelpDesk-api
docker compose up --build
```

API em **http://localhost:8000** · Swagger em **http://localhost:8000/docs** · ReDoc em **http://localhost:8000/redoc**

Parar: `docker compose down` (dados preservados no volume `dados_mysql`).
Limpar tudo: `docker compose down -v`.

**Frontend local** (containers rodando):
```bash
cd frontend
npm install
npm run dev
```
Abra a URL exibida pelo Vite (padrão **http://localhost:5173**). O servidor de desenvolvimento do Vite encaminha `/api` para `http://127.0.0.1:8000`; altere com `HELPDESK_API_ALVO`. A API **não tem middleware de CORS**, então o frontend precisa ser servido por esse proxy (ou outro proxy reverso que mapeie `/api` para a API). Módulos ES exigem HTTP; `file://` não funciona.

### Variáveis de ambiente (resumo)

| Variável | Default | Uso |
|---|---|---|
| `DATABASE_URL` | — | Conexão MySQL (obrigatória) |
| `SECRET_KEY` | — | Assinatura JWT, mínimo de 32 bytes (obrigatória) |
| `ALGORITHM` | `HS256` | Algoritmo dos tokens |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Validade do token de acesso |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Validade do token de renovação |

> O `.env` na raiz do repositório guarda segredos e é ignorado pelo Git. **Nunca commite** a `SECRET_KEY`, a senha do banco ou um `.env` real.

[Detalhes: comandos Alembic, testes, lista completa de variáveis → `detalhes.md`](detalhes.md#comandos-alembic-migrações)

## Como usar

**Interface web:** não há cadastro público. Na tela de login, **Solicite uma conta** apenas informa que o usuário deve pedir ao administrador da empresa; não envia solicitação nem cria a conta.

Em uma instalação nova:

1. Crie o primeiro administrador pela API, usando `POST /usuario/inicializar-admin` no Swagger. Envie `nome`, `email` e `senha`; essa rota fica disponível somente enquanto o banco ainda não tem usuários.
2. Entre com o e-mail e a senha definidos. O administrador inicial é encaminhado à lista de chamados.
3. Abra **Usuários** e use **Novo usuário** para cadastrar cada pessoa com nome, e-mail e senha inicial. As contas novas começam sempre como **Funcionário**.
4. Conceda acesso de técnico ou administrador em **Editar acesso**. Também é possível desativar contas; contas desativadas não conseguem entrar.
5. Abra **Categorias** e crie pelo menos uma categoria ativa antes de abrir chamados.

**Via API (curl):**

```bash
# 1. Criar o primeiro administrador (somente banco vazio, 201)
curl -X POST http://localhost:8000/usuario/inicializar-admin \
  -H "Content-Type: application/json" \
  -d '{"nome": "Ana", "email": "ana@email.com", "senha": "senha123"}'

# 2. Login (form-urlencoded, OAuth2)
curl -X POST http://localhost:8000/auth/login \
  -d "username=ana@email.com&password=senha123"

# 3. Criar uma categoria (admin)
TOKEN="cole-o-token-de-acesso-aqui"
curl -X POST http://localhost:8000/categoria \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Rede"}'

# 4. Criar uma conta de funcionário (admin; sempre nasce como funcionario)
curl -X POST http://localhost:8000/usuario \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Bruno", "email": "bruno@email.com", "senha": "senha123"}'

# 5. Abrir um chamado (como o funcionário)
curl -X POST http://localhost:8000/chamados \
  -H "Authorization: Bearer $TOKEN_FUNCIONARIO" \
  -H "Content-Type: application/json" \
  -d '{"titulo": "Sem internet", "descricao": "Não conecta desde as 9h", "id_categoria": 1}'
```

[Exemplos completos: refresh, fila, comentários, resolver, fechar, devolver, redistribuir, histórico → `detalhes.md`](detalhes.md#exemplos-completos-de-api-curl)

## Endpoints

Todas as rotas exigem `Authorization: Bearer <access_token>`, exceto quando indicado.

| Método | Rota | Quem pode usar | Descrição |
|---|---|---|---|
| `GET` | `/` | Público | Verificação simples (`Hello World`) |
| `POST` | `/auth/login` | Público | Login (form-urlencoded; retorna access + refresh) |
| `POST` | `/auth/refresh` | Refresh token no corpo | Emite um novo token de acesso |
| `POST` | `/usuario/inicializar-admin` | Público (somente banco vazio) | Cria o primeiro administrador |
| `PATCH` | `/usuario/admin` | Qualquer autenticado | Atalho de desenvolvimento: promove a si mesmo a admin |
| `GET` | `/usuario` | Admin | Lista usuários |
| `GET` | `/usuario/me` | Autenticado | Perfil próprio |
| `PUT` | `/usuario/me` | Autenticado | Atualiza nome, e-mail e/ou senha do próprio perfil |
| `POST` | `/usuario` | Admin | Cria conta (sempre `funcionario`) |
| `GET` | `/usuario/{id}` | Admin | Consulta usuário por ID |
| `PUT` | `/usuario/{id}` | Admin | Altera perfil (`tipo`) e/ou situação (`ativo`) |
| `DELETE` | `/usuario/{id}` | Admin | Desativa conta (exclusão lógica) |
| `GET` | `/categoria` | Autenticado | Lista categorias (`incluir_inativas=true` só admin) |
| `GET` | `/categoria/{id}` | Autenticado | Consulta categoria por ID |
| `POST` | `/categoria` | Admin | Cria categoria |
| `PUT` | `/categoria/{id}` | Admin | Renomeia e/ou ativa/desativa categoria |
| `DELETE` | `/categoria/{id}` | Admin | Desativa categoria (exclusão lógica) |
| `GET` | `/chamados` | Autenticado | Lista chamados (filtros, ordenação, paginação) |
| `GET` | `/chamados/{id}` | Autenticado (regra de visibilidade) | Consulta chamado por ID |
| `POST` | `/chamados` | Autenticado | Abre chamado (`aberto`, prioridade `nao_classificada`) |
| `PUT` | `/chamados/{id}/prioridade` | Técnico | Classifica prioridade (chamado não fechado) |
| `PUT` | `/chamados/{id}/categoria` | Técnico | Troca categoria (ativa, chamado não fechado) |
| `POST` | `/chamados/{id}/assumir` | Técnico | Assume chamado aberto sem responsável |
| `POST` | `/chamados/{id}/aguardar-resposta` | Técnico responsável | `em_andamento` → `aguardando_resposta` |
| `POST` | `/chamados/{id}/retomar` | Técnico responsável | `aguardando_resposta` → `em_andamento` |
| `POST` | `/chamados/{id}/resolver` | Técnico responsável | `em_andamento` → `resolvido` (com texto da solução) |
| `GET` | `/chamados/{id}/resolucao` | Com acesso ao chamado | Última solução registrada |
| `POST` | `/chamados/{id}/fechar` | Solicitante | `resolvido` → `fechado` |
| `POST` | `/chamados/{id}/devolver` | Solicitante | `resolvido` → `em_andamento` (com motivo) |
| `PUT` | `/chamados/{id}/responsavel` | Admin | Redistribui chamado atribuído e não fechado |
| `POST` | `/chamados/{id}/comentarios` | Técnico | Adiciona comentário interno |
| `GET` | `/chamados/{id}/comentarios` | Técnico ou admin | Lista comentários internos |
| `GET` | `/chamados/{id}/historico` | Admin | Lista histórico de auditoria |

A listagem de chamados aceita `status`, `prioridade`, `id_categoria`, `id_tecnico`, `sem_tecnico` (bool), `ordem` (`aberto_em`, `id`, `prioridade`, `status`), `direcao` (`asc`/`desc`), `limite` (1–100, padrão 20) e `deslocamento`. A resposta não inclui o total de registros.

## Regras de negócio

| Recurso | Regra |
|---|---|
| Perfil | `funcionario` vê somente os próprios chamados; `tecnico` e `administrador` veem todos |
| Visibilidade | Funcionário acessando chamado de outro usuário → `404` |
| Abertura | Qualquer autenticado; título, descrição e categoria ativa; solicitante vem do token |
| Atribuição | Técnico assume chamado `aberto` sem técnico; linha travada com `SELECT ... FOR UPDATE`, segunda tentativa → `409` |
| Prioridade / categoria | Qualquer técnico pode alterar em chamados não fechados; exige categoria ativa |
| Ações de atendimento | `aguardar-resposta`, `retomar` e `resolver` somente pelo técnico responsável |
| Solução | Texto obrigatório, registrado como evento de histórico enquanto `em_andamento` |
| Fechar / devolver | Somente o solicitante, somente em `resolvido`; `fechar` preenche `concluido_em`, `devolver` exige motivo e mantém o mesmo técnico |
| Redistribuição | Somente admin; chamado precisa estar atribuído e não fechado; destino deve ser técnico ativo; status não muda |
| Chamado fechado | Terminal: não aceita prioridade, categoria, redistribuição nem novas transições |
| Comentários internos | Somente técnicos criam; técnicos e administradores leem; invisíveis para funcionários |
| Histórico | Somente admin; registra abertura, atribuição, status, prioridade, categoria, resolução, devolução, fechamento e redistribuição com autor, data, valor anterior e novo |
| Usuários | Sem cadastro público; admin cria contas sempre como `funcionario`; exclusão é lógica (`ativo=false`) |
| Último admin | Não é possível desativar nem rebaixar o último administrador ativo → `409` |
| Categorias | Exclusão lógica; categorias inativas não podem ser usadas; ocultas para não-admin (`404`), `incluir_inativas` só admin |
| Sessão | Token de acesso 30 min; renovação 7 dias e **sem rotação**; troca de senha ou desativação invalida tokens antigos (`versao_token`) |
| Senha | 8–128 caracteres, não pode ser só espaços, hash com Argon2 |
| Rate limit | Padrão 120 req/min/IP; login 10/min; `GET /chamados` 240/min |

> [!CAUTION]
> A rota `PATCH /usuario/admin` permite que qualquer usuário autenticado se torne administrador. É um atalho de desenvolvimento e precisa ser removida ou protegida antes de qualquer exposição pública.

> [!NOTE]
> `POST /usuario/inicializar-admin` funciona somente enquanto o banco não tem usuários (contas inativas contam) e exige MySQL. Chamadas simultâneas: uma responde `201`, a outra `409`.

## Códigos de status

| Código | Quando acontece |
|---|---|
| `200` | Leituras, login, renovação, atualizações, ações de status, autopromoção |
| `201` | Criação de usuário, categoria, chamado e comentário; criação do admin inicial |
| `204` | `DELETE` em usuários e categorias (exclusão lógica) |
| `401` | Token ausente/inválido/expirado; usuário inativo ou inexistente; versão de token antiga; credenciais inválidas |
| `403` | Perfil insuficiente; não é o técnico responsável ou o solicitante; `incluir_inativas` por não-admin |
| `404` | Registro inexistente; funcionário acessando chamado de outro; categoria inativa para não-admin |
| `409` | E-mail duplicado; chamado já atribuído; transição de status inválida; chamado fechado; último admin ativo; bootstrap com usuários existentes |
| `422` | Erro de validação Pydantic; categoria inativa/inexistente no chamado; técnico inválido; ID fora da faixa |
| `429` | Rate limit excedido (header `Retry-After`) |
| `503` | `inicializar-admin` em banco não-MySQL, sem banco selecionado ou com lock indisponível |

## Modelo de dados

```text
usuarios (1) ──< chamados        (solicitante, id_usuario)
usuarios (1) ──< chamados        (técnico, id_tecnico, que pode ser nulo)
usuarios (1) ──< comentarios_internos
usuarios (1) ──< historico_chamados
categorias (1) ──< chamados
chamados (1) ──< comentarios_internos
chamados (1) ──< historico_chamados
```

| Tabela | Campos principais |
|---|---|
| `usuarios` | `id`, `nome`, `email` (único), `senha_hash`, `versao_token`, `tipo` (`funcionario`/`tecnico`/`administrador`), `ativo` |
| `categorias` | `id`, `nome`, `ativo` |
| `chamados` | `id`, `id_usuario`, `id_tecnico`, `id_categoria`, `titulo`, `descricao`, `aberto_em`, `concluido_em`, `status`, `prioridade` |
| `comentarios_internos` | `id`, `id_chamado`, `id_usuario`, `conteudo`, `criado_em` |
| `historico_chamados` | `id`, `id_chamado`, `id_usuario`, `tipo`, `anterior`, `novo`, `criado_em` |

- Relações são **1:N** sem `relationship` do ORM; os joins são feitos explicitamente nas consultas das rotas
- `status`, `prioridade` e `usuarios.tipo` usam enums do MySQL; valores de `prioridade`: `nao_classificada`, `baixa`, `media`, `alta`, `critica`
- FKs não têm cláusula `ON DELETE` (padrão do MySQL); a exclusão é lógica em todo o sistema
- Datas são armazenadas como `DATETIME` UTC sem fuso e devolvidas como strings ISO sem offset
- A `resolucao` é um evento de histórico do tipo `resolucao`, não uma coluna do chamado

## Detalhes técnicos

Comandos Alembic, lista completa de variáveis, testes, exemplos completos de curl, estrutura de pastas, decisões técnicas (ADR), qualidade, notas do frontend e CI:

→ **[`detalhes.md`](detalhes.md)**
