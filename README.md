# Episteme — Serviço de Comunicação

Microsserviço responsável pela criação, agendamento, publicação, edição com controle de concorrência otimista e consulta de comunicados institucionais no ecossistema **Episteme**.

## Stack

- **Python** `>= 3.12`
- **FastAPI** + **Pydantic / pydantic-settings**
- **SQLAlchemy** + **Alembic**
- **PostgreSQL** (`psycopg[binary]`) — compatível com SQLite em testes
- **PyJWT**
- **Poetry** (gerenciamento de dependências e ambiente virtual)
- **Pytest** + **HTTPX** (testes automatizados)

## Relações com outros serviços

- **Episteme-Identidade** (`:9000`): emite os tokens JWT validados por este serviço utilizando a mesma `SECRET_KEY` e o mesmo `ALGORITHM`.
- Consumido pelo **Frontend-Episteme** (`http://localhost:5173`) para exibição de comunicados vigentes a alunos e docentes e para gestão completa pela Coordenação/Admin.

## Pré-requisitos e instalação

- Python `>= 3.12`
- Poetry instalado
- Banco PostgreSQL acessível (ou SQLite para desenvolvimento rápido)

```bash
poetry install
```

## Variáveis de ambiente

Crie um arquivo `.env` na raiz do repositório (não versionado; já consta no `.gitignore`) com base em `comunicacao/settings.py`:

| Variável | Obrigatória | Descrição |
|---|---|---|
| `DATABASE_URL` | Sim | String de conexão SQLAlchemy (ex.: `postgresql+psycopg://usuario:senha@localhost:5432/episteme`). |
| `DATABASE_SCHEMA` | Não | Schema opcional no PostgreSQL (padrão vazio). |
| `SECRET_KEY` | Sim | Chave de validação do JWT. Deve ser idêntica à do `Episteme-Identidade`. |
| `ALGORITHM` | Sim | Algoritmo JWT (ex.: `HS256`). |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Sim | Validade do token em minutos. |
| `CORS_ORIGINS` | Não | Origens permitidas separadas por vírgula (padrão: `http://localhost:5173`). |

## Migrações e carga inicial

As migrações Alembic ficam em `migrations/versions`.

```bash
# Aplicar migrações pendentes
poetry run alembic upgrade head

# Gerar nova migração após alterar modelos
poetry run alembic revision --autogenerate -m "descrição da mudança"

# Popular comunicados iniciais de desenvolvimento (opcional)
poetry run python -m comunicacao.seed
```

## Execução local

Porta padrão do serviço no ecossistema Episteme: **`9003`**.

```bash
poetry run fastapi dev comunicacao/app.py --port 9003
```

- Health check: `GET http://127.0.0.1:9003/`
- Documentação interativa (Swagger / OpenAPI): `http://127.0.0.1:9003/docs`

## Regras de publicação e vigência

- Usuários comuns (alunos e docentes) visualizam exclusivamente comunicados publicados (`publicado=true`) dentro da janela de vigência (`inicio_em <= agora` e `expira_em > agora`, quando informados).
- Administradores podem filtrar por `situacao` (`todos`, `publicados`, `programados`, `rascunhos`, `expirados`), `incluir_rascunhos` e `somente_vigentes`.
- A atualização (`PUT /comunicados/{comunicado_id}`) suporta controle de concorrência otimista via campo `versao` (retornando `409 Conflict` em caso de divergência) e valida que `expira_em` seja posterior a `inicio_em`.

## Rotas principais

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| `GET` | `/` | Público | Verificação de disponibilidade (`{"mensagem": "OK"}`). |
| `GET` | `/comunicados` | Autenticado | Lista comunicados vigentes (ou todos/filtrados por `situacao` para admin). |
| `GET` | `/comunicados/{comunicado_id}` | Autenticado | Consulta detalhes de um comunicado (respeitando vigência para não-admin). |
| `POST` | `/comunicados` | Admin | Cria comunicado (publicado, programado ou rascunho). |
| `PUT` | `/comunicados/{comunicado_id}` | Admin | Atualiza comunicado com incremento de `versao` e checagem de concorrência. |
| `DELETE` | `/comunicados/{comunicado_id}` | Admin | Remove comunicado. |

## Testes

```bash
poetry run pytest
```
