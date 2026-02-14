# CI Pipeline

Auto-ZAP includes a comprehensive CI pipeline (`.github/workflows/ci.yml`) with 8 jobs that verify every aspect of the project on each push.

---

## Pipeline Overview

```
lint ──┬── test-linux (matrix: 3 tests)
       ├── test-windows
       ├── test-action-linux
       ├── docs
       ├── feature-parity
       └── security
              │
              └── ci-summary (aggregates all results)
```

The `lint` job runs first; all other test jobs run in parallel after it passes.

---

## Jobs

### 1. Lint & Syntax Check

Validates code quality across all languages:

| Check | Tool | Target |
|-------|------|--------|
| Bash linting | ShellCheck | `auto-zap.sh` |
| Bash syntax | `bash -n` | `auto-zap.sh` |
| PowerShell linting | PSScriptAnalyzer | `auto-zap.ps1` |
| PowerShell syntax | `Parser::ParseFile` | `auto-zap.ps1` |
| YAML validation | Python `yaml.safe_load` | `action.yml`, all workflows |
| NSIS structure | `grep` checks | `build/installer.nsi` |

### 2. Test Linux (matrix)

Runs three tests against `auto-zap.sh`:

| Test | Command | Expected Exit |
|------|---------|--------------|
| Help flag | `./auto-zap.sh --help` | 0 |
| Unreachable target | `./auto-zap.sh --url http://localhost:19999` | 1 |
| Dry run (static HTML) | `cd test-apps/static-html && ../../auto-zap.sh --dry-run` | 0 |

### 3. Test Windows

Validates the PowerShell script on `windows-latest`:
- Syntax validation via `Parser::ParseFile`
- Parameter validation — checks all expected parameters exist (Url, Port, FullScan, AuthUser, etc.)

### 4. Test Action (Linux)

Full integration test:
1. Caches ZAP installation (weekly cache key)
2. Downloads and installs ZAP locally if not cached
3. Creates a test HTML app (two pages)
4. Starts a Python HTTP server on port 8888
5. Runs the composite action with `url: http://localhost:8888`
6. Verifies outputs: report paths, vulnerability counts
7. Uploads test reports as artifacts (7-day retention)

### 5. Documentation Check

Validates documentation completeness:
- README sections present (Quick Start, Frameworks, Actions, Linux, Windows, etc.)
- Download links resolve (HTTP HEAD requests)
- Required files exist (scripts, workflows, build files)
- `action.yml` inputs cross-referenced with README

### 6. Feature Parity

Compares `auto-zap.ps1` and `auto-zap.sh`:
- Framework detection files (17 markers checked in both scripts)
- CLI parameter names
- ZAP API endpoints (spider, active scan, context, OpenAPI, GraphQL, etc.)

### 7. Security Check

Self-scans the codebase:
- Hardcoded secrets (passwords, tokens, API keys with 8+ chars)
- File permissions (`auto-zap.sh` executable bit)
- Dangerous patterns (`rm -rf /`, excessive `eval` usage)

### 8. CI Summary

Aggregates results from all jobs:
- Generates a GitHub step summary table
- Fails the workflow if lint, test-linux, test-windows, or security failed

---

## Triggering

The CI pipeline runs on:
- Push to `main`, `master`, `develop`
- Pull requests to `main`, `master`
- Manual dispatch (`workflow_dispatch`)
- Called by the release pipeline (`workflow_call`)
