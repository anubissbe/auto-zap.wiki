# Quick Start

Get a security scan running in under a minute.

---

## GitHub Actions

Add one line to your workflow:

```yaml
name: Security Scan
on: [push]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: anubissbe/auto-zap@v1
```

Auto-ZAP detects your framework, installs dependencies, starts your app, scans it, and reports vulnerabilities. No configuration needed.

---

## Local (Windows)

```powershell
# Navigate to your project
cd C:\projects\my-web-app

# Run the scan
.\auto-zap.ps1
```

Or scan a running app directly:

```powershell
.\auto-zap.ps1 -Url http://localhost:3000
```

---

## Local (Linux / macOS)

```bash
cd ~/projects/my-web-app

# Auto-detect everything
./auto-zap.sh

# Or scan a running app
./auto-zap.sh --url http://localhost:3000
```

---

## What Happens

Auto-ZAP runs a complete 12-step pipeline:

1. Checks prerequisites (ZAP, Java, Docker)
2. Detects your web framework
3. Starts database containers if needed
4. Installs dependencies
5. Runs database migrations
6. Starts your application
7. Launches OWASP ZAP
8. Configures scan context and technology stack
9. Imports API specs (OpenAPI/Swagger/GraphQL)
10. Configures authentication (if provided)
11. Runs spider + active vulnerability scan
12. Generates reports and cleans up

---

## Output

After scanning, you'll find:

| File | Format | Purpose |
|------|--------|---------|
| `zap-report-<timestamp>.html` | HTML | Human-readable vulnerability report |
| `zap-report-<timestamp>.json` | JSON | Machine-readable for CI pipelines |
| `zap-report-<timestamp>.sarif` | SARIF | GitHub Code Scanning integration |

The process exits with code `1` if HIGH severity vulnerabilities are found, `0` otherwise.

---

## Next Steps

- [[CLI Reference]] — Full list of parameters
- [[Configuration File]] — Customize with `.auto-zap.json`
- [[Authentication]] — Scan authenticated areas
- [[Framework Detection]] — See all supported frameworks
