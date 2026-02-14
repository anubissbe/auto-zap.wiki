# Contributing

Guide for building from source, running tests, and contributing to Auto-ZAP.

---

## Prerequisites

- **Git**
- **PowerShell 7+** (for Windows scripts and build)
- **Bash** (for Linux/macOS scripts)
- **Java 11+** (for local ZAP testing)
- **Docker** (optional, for container-based tests)
- **NSIS 3.10+** (only for building the Windows installer)

---

## Getting the Source

```bash
git clone https://github.com/anubissbe/auto-zap.git
cd auto-zap
```

---

## Running Locally

### Linux / macOS

```bash
chmod +x auto-zap.sh
./auto-zap.sh --help
./auto-zap.sh --dry-run          # Test detection without scanning
```

### Windows

```powershell
.\auto-zap.ps1 -DryRun           # Test detection without scanning
.\auto-zap.ps1 -VerboseLog       # Detailed output
```

---

## Building the Windows Installer

```powershell
cd build

# Full build (downloads ZAP + JRE, compiles installer)
.\build.ps1

# Use cached downloads
.\build.ps1 -SkipDownload

# Skip code signing
.\build.ps1 -SkipSign

# Skip both
.\build.ps1 -SkipDownload -SkipSign
```

Output: `dist/Auto-ZAP-Setup.exe`

### Build Requirements

- NSIS 3.10+: `choco install nsis -y --version=3.10`
- Windows SDK (for signtool, optional with `-SkipSign`)

---

## Building the Portable ZIP

```powershell
# Ensure build/staging/zap and build/staging/jre exist (from a build run)
$bundleDir = "dist/Auto-ZAP-portable"
New-Item -ItemType Directory -Path $bundleDir -Force

Copy-Item auto-zap.ps1, auto-zap.sh, action.yml, README.md, LICENSE $bundleDir
Copy-Item build/auto-zap.cmd, build/Invoke-AutoZap.ps1 $bundleDir
Copy-Item -Path "build/staging/zap" -Destination "$bundleDir/zap" -Recurse
Copy-Item -Path "build/staging/jre" -Destination "$bundleDir/jre" -Recurse

Compress-Archive -Path $bundleDir -DestinationPath "dist/Auto-ZAP-portable.zip"
```

---

## Running Tests

The CI pipeline runs automatically on push, but you can run checks locally:

### ShellCheck

```bash
shellcheck auto-zap.sh
```

### PSScriptAnalyzer

```powershell
Install-Module -Name PSScriptAnalyzer -Force -Scope CurrentUser
Invoke-ScriptAnalyzer -Path auto-zap.ps1 -Severity Warning,Error
```

### Dry-Run Test

```bash
cd test-apps/static-html
../../auto-zap.sh --dry-run
```

---

## Project Structure

| File | Purpose |
|------|---------|
| `auto-zap.sh` | Main scanner script (Linux/macOS) |
| `auto-zap.ps1` | Main scanner script (Windows) |
| `action.yml` | GitHub Action composite definition |
| `build/build.ps1` | Installer build script |
| `build/installer.nsi` | NSIS installer definition |
| `build/auto-zap.cmd` | CMD launcher for bundled installations |
| `build/Invoke-AutoZap.ps1` | PowerShell launcher for bundled installations |
| `.github/workflows/ci.yml` | CI pipeline |
| `.github/workflows/release.yml` | Release pipeline |
| `.github/workflows/security-scan.yml` | Self-scan workflow |

---

## Feature Parity

When adding a feature, implement it in **both** scripts:
- `auto-zap.sh` (Bash)
- `auto-zap.ps1` (PowerShell)

The CI pipeline's "Feature Parity" job verifies that framework detection, CLI parameters, and ZAP API endpoints are consistent between both scripts.

---

## Creating a Release

1. Update version numbers if needed
2. Commit all changes
3. Tag and push:

```bash
git tag v1.7.0
git push origin v1.7.0
```

The release pipeline handles the rest: CI gate, build, ZIP creation, and GitHub Release publication.

---

## License

MIT License. See [LICENSE](https://github.com/anubissbe/auto-zap/blob/master/LICENSE).

Bundled components:
- OWASP ZAP — Apache License 2.0
- Eclipse Temurin JRE 17 — GPLv2 with Classpath Exception
