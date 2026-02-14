# Architecture

Internal design details of Auto-ZAP.

---

## Component Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Auto-ZAP                              │
├─────────────┬─────────────┬─────────────────────────────┤
│ auto-zap.sh │ auto-zap.ps1│ action.yml (composite)      │
│ (Linux/Mac) │ (Windows)   │ (GitHub Actions wrapper)     │
├─────────────┴─────────────┴─────────────────────────────┤
│              Shared Logic (feature parity)               │
│  Framework Detection │ DB Provisioning │ Auth Handling   │
│  ZAP Management      │ Report Generation│ Cleanup       │
├─────────────────────────────────────────────────────────┤
│              External Dependencies                       │
│  OWASP ZAP (local or Docker) │ Java 11+ │ Docker        │
└─────────────────────────────────────────────────────────┘
```

---

## Script Architecture

Both `auto-zap.sh` and `auto-zap.ps1` follow the same structure:

1. **Parameter parsing** — CLI flags, environment variables
2. **Config loading** — `.auto-zap.json`, `.env` files
3. **Discovery phase** — Framework, database, monorepo detection
4. **Provisioning phase** — DB, dependencies, migrations
5. **Execution phase** — App startup, ZAP launch, scanning
6. **Reporting phase** — HTML, JSON, SARIF generation
7. **Cleanup phase** — Process termination, container removal

### Feature Parity

Both scripts are maintained in feature parity. The CI pipeline includes a dedicated "Feature Parity" job that verifies:
- Same framework detection markers
- Same CLI parameter coverage
- Same ZAP API endpoint usage

---

## Discovery Manifest

Before scanning, Auto-ZAP builds a manifest summarizing all detection results:

```
Pre-Scan Configuration Summary
--------------------------------------------------
Config       : .auto-zap.json
Framework    : Node.js (pnpm) - Next.js
Target URL   : http://localhost:3000
Port         : 3000
Database     : PostgreSQL
ZAP Source   : Local
ZAP Port     : 8091 (dynamic)
Monorepo     : Yes (root: myapp)
Redis        : localhost:6379
Compose      : docker-compose.yml
Auth         : JSON login (admin)
API Spec     : OpenAPI 3.0 (swagger.json)
--------------------------------------------------
```

---

## Dynamic Port Allocation

Auto-ZAP uses port 8090 for the ZAP API by default. If occupied:

1. Check if port 8090 is free
2. If not, scan ports 8091-8190
3. Use the first free port found
4. Report the selected port in logs

This enables running multiple scans in parallel.

---

## Process Cleanup

All processes are cleaned up on exit, including `Ctrl+C` (via trap handler on Linux, try/finally on Windows):

| Resource | Cleanup Method |
|----------|---------------|
| Application | Kill process tree (PID) |
| Background services | Kill each service PID |
| ZAP (local) | API shutdown call + force kill |
| ZAP (Docker) | `docker stop <container>` |
| Database containers | `docker stop` (only if started by Auto-ZAP) |
| Docker Compose | `docker compose down` (only if started by Auto-ZAP) |
| Temp auth users | Framework-specific deletion |

Containers and processes that existed before Auto-ZAP ran are never touched.

---

## Timeouts Reference

| Operation | Timeout |
|-----------|---------|
| ZAP startup | 120 seconds |
| App health check | 180 seconds |
| Database connection (PostgreSQL/MySQL/MongoDB) | 60 seconds |
| Database connection (Redis) | 30 seconds |
| Service startup | 120 seconds (configurable) |
| Spider (baseline) | 180 seconds |
| Spider (full scan) | 600 seconds |
| Ajax spider (baseline) | 120 seconds |
| Ajax spider (full scan) | 300 seconds |
| Active scan (baseline) | 1800 seconds (30 min) |
| Active scan (full scan) | 3600 seconds (60 min) |

---

## ZAP API Usage

Auto-ZAP interacts with ZAP via its REST API:

| Endpoint | Purpose |
|----------|---------|
| `context/action/newContext` | Create scan context |
| `context/action/includeInContext` | Add URL patterns |
| `spider/action/scan` | Start traditional spider |
| `spider/view/status` | Poll spider progress |
| `ajaxSpider/action/scan` | Start Ajax (JS) spider |
| `ajaxSpider/view/status` | Poll Ajax spider progress |
| `ascan/action/scan` | Start active vulnerability scan |
| `ascan/view/status` | Poll active scan progress |
| `openapi/action/importUrl` | Import OpenAPI/Swagger spec |
| `graphql/action/importUrl` | Import GraphQL schema |
| `authentication/action/setAuthenticationMethod` | Configure auth |
| `core/other/htmlreport` | Generate HTML report |
| `core/other/jsonreport` | Generate JSON report |
| `core/action/shutdown` | Graceful shutdown |

---

## File Layout

```
auto-zap/
  auto-zap.sh               # Linux/macOS scanner (main script)
  auto-zap.ps1              # Windows scanner (main script)
  action.yml                # GitHub Action composite definition
  .auto-zap.json            # (user-created) Project config
  README.md
  LICENSE
  build/
    build.ps1               # Windows installer build script
    installer.nsi           # NSIS installer definition
    auto-zap.cmd            # CMD launcher (bundled in installer/ZIP)
    Invoke-AutoZap.ps1      # PowerShell launcher (bundled in installer/ZIP)
  .github/
    workflows/
      ci.yml                # CI pipeline (8 jobs)
      release.yml           # Release pipeline (3 jobs)
      security-scan.yml     # Self-scan workflow
    dependabot.yml          # Dependency update config
  test-apps/
    static-html/            # Test app for CI
```
