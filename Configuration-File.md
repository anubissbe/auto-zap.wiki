# Configuration File

Create `.auto-zap.json` in your project root for advanced control. All fields are optional. CLI parameters override config values, and config values override auto-detection.

---

## Full Example

```json
{
  "command": "npm run dev",
  "port": 3000,
  "install": "npm ci",
  "installDir": ".",
  "webAppDir": "apps/web",
  "healthCheckUrl": "/api/health",
  "authUser": "admin",
  "authPassword": "password123",
  "authUrl": "/api/auth/login",
  "authType": "json",
  "autoAuth": true,
  "exclude": [".*\\/api\\/webhook.*", ".*\\/admin\\/debug.*"],
  "migrations": ["npx prisma db push", "npx prisma db seed"],
  "preStart": ["npm run build"],
  "env": {
    "NODE_ENV": "development",
    "DATABASE_URL": "postgresql://user:pass@localhost:5432/mydb"
  },
  "services": [
    {
      "label": "API Server",
      "command": "npm run api",
      "dir": "apps/api",
      "waitFor": "http://localhost:4000/health",
      "timeout": 120
    }
  ],
  "compose": {
    "file": "docker-compose.yml",
    "services": ["db", "redis"]
  }
}
```

---

## Field Reference

### Application Settings

| Field | Type | Description |
|-------|------|-------------|
| `command` | string | Start command (overrides detected command) |
| `port` | number | Application port (overrides detected port) |
| `install` | string | Dependency install command |
| `installDir` | string | Directory to run install command in |
| `webAppDir` | string | Web app subdirectory (for monorepos) |
| `healthCheckUrl` | string | Custom health check endpoint path |

### Authentication

| Field | Type | Description |
|-------|------|-------------|
| `authUser` | string | Username for authenticated scanning |
| `authPassword` | string | Password for authenticated scanning |
| `authUrl` | string | Login endpoint URL |
| `authType` | string | `"form"`, `"json"`, or `"bearer"` |
| `autoAuth` | boolean | Auto-create temporary test user |

### Scan Configuration

| Field | Type | Description |
|-------|------|-------------|
| `exclude` | string[] | Regex patterns to exclude from scanning |
| `migrations` | string[] | Migration commands to run before app start |
| `preStart` | string[] | Commands to run after migrations, before app start |

### Environment

| Field | Type | Description |
|-------|------|-------------|
| `env` | object | Environment variables set before each command |

### Background Services

| Field | Type | Description |
|-------|------|-------------|
| `services` | array | Background services to start before the main app |

Each service object:

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `label` | string | No | Display name for logging |
| `command` | string | Yes | Command to start the service |
| `dir` | string | No | Working directory (default: `.`) |
| `waitFor` | string | No | URL to poll until service is ready |
| `timeout` | number | No | Max seconds to wait (default: 120) |

### Docker Compose

| Field | Type | Description |
|-------|------|-------------|
| `compose` | object | Docker Compose configuration |
| `compose.file` | string | Path to compose file |
| `compose.services` | string[] | Specific services to start |

---

## Priority Order

Auto-ZAP resolves configuration in this order (highest priority first):

1. **CLI parameters** — `--url`, `--port`, etc.
2. **`.auto-zap.json`** — Project-level configuration
3. **`.env` files** — Environment variables
4. **Auto-detection** — Framework, port, database, etc.

---

## Minimal Examples

### Override the start command

```json
{
  "command": "npm run start:test",
  "port": 4000
}
```

### Monorepo web app

```json
{
  "webAppDir": "apps/web",
  "install": "pnpm install --filter web..."
}
```

### Custom database + migrations

```json
{
  "env": {
    "DATABASE_URL": "postgresql://postgres:postgres@localhost:5432/testdb"
  },
  "migrations": [
    "npx prisma migrate deploy",
    "npx prisma db seed"
  ]
}
```

### Multiple services

```json
{
  "services": [
    {
      "label": "Backend API",
      "command": "npm run api",
      "dir": "apps/api",
      "waitFor": "http://localhost:4000/health"
    },
    {
      "label": "Worker",
      "command": "npm run worker",
      "dir": "apps/worker"
    }
  ],
  "command": "npm run web",
  "port": 3000
}
```
