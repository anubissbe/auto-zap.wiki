# Scan Pipeline

Auto-ZAP runs a complete 12-step security scan pipeline. Each step is automatic and self-configuring.

---

## Pipeline Overview

| Step | Name | What Happens |
|------|------|-------------|
| **0** | Prerequisites | Checks for ZAP, Java, Docker, curl, jq |
| **1** | Framework Detection | Identifies runtime, framework, package manager, port |
| **2** | Database Provisioning | Starts database containers if needed |
| **3** | Dependency Install | Runs npm/pip/composer/bundle/etc. |
| **4** | Migrations | Runs Prisma/Django/EF Core/Ecto/Rails migrations |
| **5** | App Startup | Starts your application and waits for health check |
| **6** | ZAP Launch | Starts OWASP ZAP (local or Docker) |
| **7** | Context Config | Sets up scan context, tech stack, exclusions |
| **8** | API Import | Imports OpenAPI/Swagger/GraphQL specs |
| **9** | Auth Config | Configures authentication in ZAP |
| **10** | Scan Execution | Runs spider + Ajax spider + active scan |
| **11** | Report Generation | Creates HTML, JSON, SARIF reports and cleans up |

---

## Step Details

### Step 0: Prerequisites

Verifies the environment:
- `curl` and `jq` are available (Linux/macOS)
- Java 11+ or Docker is available
- ZAP is installed or can be auto-downloaded

### Step 1: Framework Detection

Analyzes project files to determine:
- **Runtime** (Node.js, Python, Java, .NET, PHP, Ruby, Go, Rust, Elixir, Deno)
- **Framework** (Next.js, Django, Spring Boot, Laravel, etc.)
- **Package manager** (npm, yarn, pnpm, bun, pip, poetry, composer, etc.)
- **Default port** (read from config files when possible)
- **Start command** (framework-specific dev server)

See [[Framework Detection]] for the complete list.

### Step 2: Database Provisioning

If a `DATABASE_URL` is detected (from `.env`, config, or environment):
1. Check if the database is already running
2. Try Docker Compose (`docker-compose.yml`)
3. Start a standalone Docker container as fallback

See [[Database Support]] for supported databases.

### Step 3: Dependency Install

Auto-detects and runs the install command:

| Lockfile | Command |
|----------|---------|
| `package-lock.json` | `npm ci` |
| `yarn.lock` | `yarn install --frozen-lockfile` |
| `pnpm-lock.yaml` | `pnpm install --frozen-lockfile` |
| `bun.lockb` | `bun install` |
| `requirements.txt` | `pip install -r requirements.txt` |
| `pyproject.toml` (Poetry) | `poetry install` |
| `pyproject.toml` (UV) | `uv sync` |
| `Pipfile` | `pipenv install` |
| `composer.json` | `composer install --no-interaction` |
| `Gemfile` | `bundle install` |
| `go.mod` | `go mod download` |
| `Cargo.toml` | `cargo build` |
| `mix.exs` | `mix deps.get` |

Skippable with `--skip-install` / `-SkipInstall`.

### Step 4: Migrations

Runs detected migration commands:

| ORM / Framework | Command |
|-----------------|---------|
| Prisma | `npx prisma migrate deploy` or `npx prisma db push` |
| Drizzle | `npx drizzle-kit push` |
| Django | `python3 manage.py migrate` |
| TypeORM | `npx typeorm migration:run` |
| Knex | `npx knex migrate:latest` |
| Sequelize | `npx sequelize db:migrate` |
| EF Core | `dotnet ef database update` |
| Rails | `bundle exec rake db:migrate` |
| Ecto (Elixir) | `mix ecto.setup` |

Can be overridden via `"migrations"` in `.auto-zap.json`.

### Step 5: App Startup

- Runs the detected (or configured) start command
- Polls the health check URL until the app responds (or timeout)
- Default health check: `http://localhost:<port>/`
- Customizable via `"healthCheckUrl"` in config

### Step 6: ZAP Launch

Starts OWASP ZAP with:
- Dynamic API key (UUID)
- Dynamic port (8090, or next free port)
- Daemon mode (no GUI)
- Waits for ZAP API to respond

See [[ZAP Execution Modes]] for details.

### Step 7: Context Configuration

- Creates a new ZAP context
- Includes the target URL pattern
- Applies technology stack filters based on detected framework
- Adds exclusion patterns (from config or defaults)

### Step 8: API Import

Automatically imports API specifications:
- **OpenAPI/Swagger**: Searches for `swagger.json`, `openapi.json`, `openapi.yaml`, `/api-docs`, `/swagger`
- **GraphQL**: Searches for `/graphql` endpoint and imports the schema

### Step 9: Auth Configuration

If authentication is provided:
- Configures ZAP's authentication handler (form or JSON)
- Sets up session management
- Adds the auth token to ZAP requests (Bearer mode)
- Creates ZAP user with provided credentials

### Step 10: Scan Execution

Runs three scan phases:

| Phase | Baseline Timeout | Full Scan Timeout |
|-------|-----------------|-------------------|
| Spider (traditional crawl) | 3 min | 10 min |
| Ajax Spider (JavaScript rendering) | 2 min | 5 min |
| Active Scan (vulnerability testing) | 30 min | 60 min |

### Step 11: Report Generation & Cleanup

**Reports generated:**
- HTML report (human-readable)
- JSON report (machine-readable)
- SARIF report (GitHub Code Scanning)

**Cleanup (all automatic):**
- Stop the application process
- Shutdown ZAP (API call + force kill)
- Stop database containers (if started by Auto-ZAP)
- Stop Docker Compose services
- Remove temporary auth users (if auto-auth was used)
