# Framework Detection

Auto-ZAP detects **13 runtimes** and **30+ frameworks** by analyzing project files, dependencies, and configuration.

---

## Node.js

Detected via `package.json`. Package manager detected from lockfiles: npm, yarn, pnpm, bun.

| Framework | Default Port | Detection Method |
|-----------|-------------|------------------|
| Next.js | 3000 | `"next"` in dependencies |
| Nuxt | 3000 | `"nuxt"` in dependencies |
| Remix | 3000 | `"@remix-run"` in dependencies |
| NestJS | 3000 | `"@nestjs/core"` in dependencies |
| AdonisJS | 3333 | `.adonisrc.ts` file |
| Express | 3000 | `"express"` in dependencies |
| Fastify | 3000 | `"fastify"` in dependencies |
| Hono | 3000 | `"hono"` in dependencies |
| SvelteKit | 5173 | `"@sveltejs/kit"` in dependencies |
| Astro | 4321 | `"astro"` in dependencies |
| Angular | 4200 | `"@angular"` in dependencies |
| Gatsby | 8000 | `"gatsby"` in dependencies |
| Vite | 5173 | `"vite"` in dependencies (reads port from `vite.config.js`) |

**Package managers:** npm (`package-lock.json`), yarn (`yarn.lock`), pnpm (`pnpm-lock.yaml`), bun (`bun.lockb`)

**ORMs:** Prisma, Drizzle, TypeORM, Knex, Sequelize (migrations auto-detected)

---

## Python

| Framework | Default Port | Detection Method |
|-----------|-------------|------------------|
| Django | 8000 | `manage.py` file |
| FastAPI | 8000 | `fastapi` or `uvicorn` in requirements |
| Flask | 5000 | `flask` in requirements |

**Package managers:** pip (`requirements.txt`), Poetry (`pyproject.toml` + `poetry.lock`), pipenv (`Pipfile`), UV (`uv.lock`)

---

## Java

| Framework | Default Port | Detection Method |
|-----------|-------------|------------------|
| Spring Boot (Maven) | 8080 | `pom.xml` (reads port from `application.properties/yml`) |
| Spring Boot (Gradle) | 8080 | `build.gradle` / `build.gradle.kts` |

---

## .NET

| Framework | Default Port | Detection Method |
|-----------|-------------|------------------|
| ASP.NET Core | 5000 | `*.csproj` file (reads port from `launchSettings.json`) |

**ORM:** Entity Framework Core (migrations auto-detected)

---

## PHP

| Framework | Default Port | Detection Method |
|-----------|-------------|------------------|
| Laravel | 8000 | `artisan` file |
| Symfony | 8000 | `symfony.lock` file |
| WordPress | 8080 | `wp-config.php` file |
| Generic PHP | 8080 | `composer.json` or `*.php` files |

---

## Ruby

| Framework | Default Port | Detection Method |
|-----------|-------------|------------------|
| Rails | 3000 | `Gemfile` (migrations auto-detected) |

---

## Go

| Framework | Default Port | Detection Method |
|-----------|-------------|------------------|
| Generic (Gin, Echo, Fiber, Chi) | 8080 | `go.mod` file |

---

## Rust

| Framework | Default Port | Detection Method |
|-----------|-------------|------------------|
| Generic (Actix, Rocket, Axum) | 8080 | `Cargo.toml` file |

---

## Elixir

| Framework | Default Port | Detection Method |
|-----------|-------------|------------------|
| Phoenix | 4000 | `mix.exs` with `:phoenix` dependency |

**ORM:** Ecto (migrations via `mix ecto.setup`)

---

## Deno

| Framework | Default Port | Detection Method |
|-----------|-------------|------------------|
| Generic | 8000 | `deno.json` / `deno.jsonc` (reads tasks) |

---

## Others

| Type | Default Port | Detection Method |
|------|-------------|------------------|
| Bun native | 3000 | `bunfig.toml` without `package.json` |
| Docker | From EXPOSE | `Dockerfile` (fallback when no framework detected) |
| Static HTML | 8080 | `index.html` (served via Python or `npx serve`) |

---

## Port Detection

Auto-ZAP reads the port from framework config files when possible:

| Source | Frameworks |
|--------|-----------|
| `vite.config.js` / `vite.config.ts` | Vite, SvelteKit |
| `application.properties` / `application.yml` | Spring Boot |
| `Properties/launchSettings.json` | ASP.NET Core |
| `.env` / `.env.local` | All (via `PORT` variable) |
| `.auto-zap.json` | All (via `"port"` field) |
| CLI flag `--port` / `-Port` | All (highest priority) |

---

## Detection Priority

1. CLI flag `--url` skips detection entirely
2. `.auto-zap.json` `"command"` and `"port"` override detection
3. Framework-specific detection (in order listed above)
4. Docker (`Dockerfile`) as second-to-last fallback
5. Static HTML (`index.html`) as last fallback
