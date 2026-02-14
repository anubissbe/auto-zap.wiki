# Database Support

Auto-ZAP automatically provisions databases when a `DATABASE_URL` is detected.

---

## Supported Databases

| Database | Connection Prefix | Docker Image | Default Port |
|----------|------------------|--------------|-------------|
| PostgreSQL | `postgresql://` or `postgres://` | `postgres:17-alpine` | 5432 |
| MySQL | `mysql://` | `mysql:8` | 3306 |
| MongoDB | `mongodb://` or `mongodb+srv://` | `mongo:7` | 27017 |
| MSSQL | `mssql://` or `sqlserver://` | `mcr.microsoft.com/mssql/server` | 1433 |
| Redis | `redis://` | `redis:7-alpine` | 6379 |
| SQLite | `sqlite://` or `file:` | — (no server needed) | — |

---

## Provisioning Strategy

Auto-ZAP tries three strategies in order:

### 1. Already Running

Checks if the database is reachable on the configured port using TCP connection test. If it responds, no action is taken.

### 2. Docker Compose

Looks for compose files in the project root:
- `docker-compose.yml`
- `docker-compose.yaml`
- `compose.yml`
- `compose.yaml`

If found, searches for matching service names (`db`, `postgres`, `mysql`, `mongo`, `redis`) and starts them.

### 3. Standalone Docker Container

Starts a fresh Docker container with sensible defaults:

```
PostgreSQL: docker run -d --name auto-zap-postgres -p 5432:5432 \
  -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=app postgres:17-alpine

MySQL: docker run -d --name auto-zap-mysql -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=app mysql:8

MongoDB: docker run -d --name auto-zap-mongo -p 27017:27017 mongo:7

Redis: docker run -d --name auto-zap-redis -p 6379:6379 redis:7-alpine
```

---

## Detection Sources

`DATABASE_URL` is read from (in priority order):
1. Environment variable
2. `.env` file in project root
3. `.env.local` file
4. `.auto-zap.json` `"env"` section
5. Framework config files (`application.properties`, `appsettings.json`, etc.)

---

## Timeouts

| Database | Connection Timeout |
|----------|--------------------|
| PostgreSQL | 60 seconds |
| MySQL | 60 seconds |
| MongoDB | 60 seconds |
| MSSQL | 60 seconds |
| Redis | 30 seconds |

---

## Docker Compose Configuration

Use `.auto-zap.json` to control Docker Compose:

```json
{
  "compose": {
    "file": "docker-compose.yml",
    "services": ["db", "redis"]
  }
}
```

If `services` is specified, only those services are started. Otherwise, all services in the compose file are started.

---

## Cleanup

Containers started by Auto-ZAP are automatically stopped and removed after the scan. Use `--keep-docker` / `-KeepDocker` to preserve them for debugging.

Containers started before Auto-ZAP ran are never touched.
