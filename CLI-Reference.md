# CLI Reference

Complete command-line reference for both platforms.

---

## Linux / macOS (`auto-zap.sh`)

```
./auto-zap.sh [options]
```

### Parameters

| Flag | Short | Argument | Description |
|------|-------|----------|-------------|
| `--url` | `-u` | URL | Target URL (skips framework auto-detection) |
| `--port` | `-p` | PORT | Override the detected application port |
| `--report-path` | `-r` | PATH | Custom path for the HTML report |
| `--full-scan` | `-f` | — | Run thorough active scan (longer timeouts) |
| `--keep-docker` | `-k` | — | Don't stop Docker containers after scan |
| `--skip-install` | `-s` | — | Skip dependency installation step |
| `--auth-user` | | USER | Username for authenticated scanning |
| `--auth-password` | | PASS | Password for authenticated scanning |
| `--auth-url` | | URL | Login endpoint URL (auto-detected if omitted) |
| `--auth-token` | | TOKEN | Pre-obtained Bearer token (skips login) |
| `--auth-type` | | TYPE | `form`, `json`, or `bearer` (auto-detected) |
| `--auto-auth` | `-a` | — | Auto-create a temp user for authenticated scanning |
| `--scan-mode` | | MODE | `auto`, `webapp`, `api`, or `static` |
| `--use-docker-zap` | | — | Force Docker-based ZAP (skip local detection) |
| `--sarif` | | — | Generate SARIF report (enabled by default) |
| `--dry-run` | | — | Show what would happen without executing |
| `--verbose` | `-v` | — | Enable verbose debug logging |
| `--help` | `-h` | — | Show help message |

### Examples

```bash
./auto-zap.sh                                       # Auto-detect everything
./auto-zap.sh --url http://localhost:3000            # Scan a running app
./auto-zap.sh --full-scan                            # Thorough scan
./auto-zap.sh --auth-user admin --auth-password pass # Authenticated scan
./auto-zap.sh --auth-token "eyJhbG..."               # Bearer token auth
./auto-zap.sh --auto-auth                            # Auto-create test user
./auto-zap.sh --scan-mode api                        # API-only scan
./auto-zap.sh --use-docker-zap                       # Force Docker ZAP
./auto-zap.sh --dry-run                              # Preview without running
```

---

## Windows (`auto-zap.ps1`)

```powershell
.\auto-zap.ps1 [parameters]
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `-Url` | string | Target URL (skips framework auto-detection) |
| `-Port` | int | Override the detected application port |
| `-ReportPath` | string | Custom path for the HTML report |
| `-FullScan` | switch | Run thorough active scan (longer timeouts) |
| `-KeepDocker` | switch | Don't stop Docker containers after scan |
| `-SkipInstall` | switch | Skip dependency installation step |
| `-AuthUser` | string | Username for authenticated scanning |
| `-AuthPassword` | string | Password for authenticated scanning |
| `-AuthUrl` | string | Login endpoint URL (auto-detected if omitted) |
| `-AuthToken` | string | Pre-obtained Bearer token (skips login) |
| `-AuthType` | string | `form`, `json`, or `bearer` (validated) |
| `-AutoAuth` | switch | Auto-create a temp user for authenticated scanning |
| `-ScanMode` | string | `auto`, `webapp`, `api`, or `static` (validated) |
| `-UseDockerZap` | switch | Force Docker-based ZAP |
| `-DryRun` | switch | Show what would happen without executing |
| `-VerboseLog` | switch | Enable verbose debug logging |

### Examples

```powershell
.\auto-zap.ps1                                                # Auto-detect everything
.\auto-zap.ps1 -Url http://localhost:3000                      # Scan a running app
.\auto-zap.ps1 -FullScan -KeepDocker                          # Full scan, keep containers
.\auto-zap.ps1 -AuthUser admin -AuthPassword secret123         # Authenticated scan
.\auto-zap.ps1 -AuthToken "eyJhbGciOiJIUzI1NiIs..."           # Bearer token auth
.\auto-zap.ps1 -AutoAuth                                       # Auto-create test user
.\auto-zap.ps1 -ScanMode api                                   # API-only scan
.\auto-zap.ps1 -UseDockerZap                                   # Force Docker ZAP
.\auto-zap.ps1 -DryRun                                         # Preview without running
.\auto-zap.ps1 -Url http://localhost:3000 -ReportPath C:\reports\scan.html
```

---

## Scan Modes

| Mode | Description |
|------|-------------|
| `auto` | Detects webapp vs API vs static, runs appropriate scan (default) |
| `webapp` | Traditional web application: spider + Ajax spider + active scan |
| `api` | API-only: skips Ajax spider, scans imported OpenAPI/GraphQL specs |
| `static` | Static HTML: passive analysis only, no active scanning |

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Scan completed, no HIGH severity vulnerabilities |
| `1` | HIGH severity vulnerabilities found, or scan failed |

---

## Environment Variables

The scripts also read these environment variables:

| Variable | Purpose |
|----------|---------|
| `ZAP_HOME` | Custom ZAP installation directory |
| `JAVA_HOME` | Java installation directory |
| `DATABASE_URL` | Database connection string (triggers auto-provisioning) |
| `PORT` | Application port override |
| `ADMIN_USER` / `TEST_USER` / `AUTH_USER` | Username for auth (read from `.env`) |
