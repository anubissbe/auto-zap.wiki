# GitHub Actions

Use Auto-ZAP as a composite GitHub Action in any workflow.

---

## Basic Usage

```yaml
name: Security Scan
on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: anubissbe/auto-zap@v1
```

---

## With Options

```yaml
- name: Run security scan
  id: scan
  uses: anubissbe/auto-zap@v1
  with:
    url: 'http://localhost:3000'
    full-scan: true
    auth-token: ${{ secrets.AUTH_TOKEN }}
    working-directory: './apps/web'

- name: Check results
  run: |
    echo "High: ${{ steps.scan.outputs.high-count }}"
    echo "Medium: ${{ steps.scan.outputs.medium-count }}"
    echo "Report: ${{ steps.scan.outputs.report-path }}"
```

---

## Upload Reports as Artifacts

```yaml
- uses: anubissbe/auto-zap@v1
  id: scan

- uses: actions/upload-artifact@v4
  if: always()
  with:
    name: security-report
    path: |
      zap-report-*.html
      zap-report-*.json
```

---

## Scheduled Scans

```yaml
on:
  schedule:
    - cron: '0 2 * * 1'  # Weekly Monday at 2 AM

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: anubissbe/auto-zap@v1
        with:
          full-scan: true
```

---

## Fail on Vulnerabilities

```yaml
- uses: anubissbe/auto-zap@v1
  id: scan

- name: Fail if HIGH vulnerabilities found
  if: steps.scan.outputs.high-count > 0
  run: |
    echo "::error::Found ${{ steps.scan.outputs.high-count }} HIGH severity vulnerabilities"
    exit 1
```

---

## Authenticated Scan

```yaml
- uses: anubissbe/auto-zap@v1
  with:
    auth-user: ${{ secrets.TEST_USER }}
    auth-password: ${{ secrets.TEST_PASSWORD }}
    auth-type: json
```

Or with auto-auth (creates a temporary test user automatically):

```yaml
- uses: anubissbe/auto-zap@v1
  with:
    auto-auth: true
```

---

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | No | auto-detect | Target URL to scan |
| `port` | No | auto-detect | Override application port |
| `report-path` | No | `zap-report-<timestamp>.html` | Custom report path |
| `full-scan` | No | `false` | Thorough scan (longer timeouts) |
| `keep-docker` | No | `false` | Keep containers after scan |
| `skip-install` | No | `false` | Skip dependency install |
| `auth-user` | No | | Username for auth |
| `auth-password` | No | | Password for auth |
| `auth-url` | No | auto-detect | Login endpoint URL |
| `auth-token` | No | | Bearer token |
| `auth-type` | No | auto-detect | `form`, `json`, or `bearer` |
| `auto-auth` | No | `false` | Auto-create temp user |
| `scan-mode` | No | `auto` | `auto`, `webapp`, `api`, or `static` |
| `verbose` | No | `false` | Enable verbose logging |
| `dry-run` | No | `false` | Preview without executing |
| `use-docker-zap` | No | `false` | Force Docker-based ZAP |
| `working-directory` | No | `.` | Working directory for the scan |

---

## Outputs

| Output | Description |
|--------|-------------|
| `report-path` | Path to the generated HTML report |
| `json-path` | Path to the generated JSON report |
| `sarif-path` | Path to the generated SARIF report |
| `high-count` | Number of HIGH severity vulnerabilities |
| `medium-count` | Number of MEDIUM severity vulnerabilities |
| `low-count` | Number of LOW severity vulnerabilities |

---

## Platform Support

| Runner | ZAP Method | Notes |
|--------|-----------|-------|
| `ubuntu-latest` | Local (Java) or Docker | Local preferred; Docker as fallback |
| `windows-latest` | Local (PowerShell) | Docker not supported on Windows runners |

---

## Monorepo Example

```yaml
- uses: anubissbe/auto-zap@v1
  with:
    working-directory: './apps/web'
```

Or configure via `.auto-zap.json` at the repository root:

```json
{
  "webAppDir": "apps/web"
}
```
