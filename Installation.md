# Installation

Auto-ZAP can be used in four ways, depending on your environment.

---

## GitHub Action (recommended for CI/CD)

No installation needed. Add to any workflow:

```yaml
- uses: anubissbe/auto-zap@v1
```

The action auto-detects the runner OS and uses the appropriate script (`auto-zap.sh` on Linux, `auto-zap.ps1` on Windows).

**Requirements:** None — the action installs ZAP automatically on the runner.

---

## Portable ZIP (recommended for local Windows use)

Download the portable bundle from the [latest release](https://github.com/anubissbe/auto-zap/releases/latest):

| Asset | Size | Contents |
|-------|------|----------|
| `Auto-ZAP-v*.portable.zip` | ~143 MB | Scripts + OWASP ZAP 2.16.1 + Temurin JRE 17 |

**Extract and run:**

```powershell
Expand-Archive Auto-ZAP-v1.6.0-portable.zip -DestinationPath .
cd Auto-ZAP-portable

# Option 1: CMD launcher (sets JAVA_HOME automatically)
.\auto-zap.cmd

# Option 2: PowerShell launcher
.\Invoke-AutoZap.ps1

# Option 3: Direct script (if Java/ZAP already on PATH)
.\auto-zap.ps1 -Url http://localhost:3000
```

**What's inside:**

```
Auto-ZAP-portable/
  auto-zap.ps1           # Windows scanner script
  auto-zap.sh            # Linux/macOS scanner script
  auto-zap.cmd           # Windows CMD launcher (sets JAVA_HOME)
  Invoke-AutoZap.ps1     # PowerShell launcher (sets JAVA_HOME)
  action.yml             # GitHub Action definition
  README.md
  LICENSE
  zap/                   # OWASP ZAP 2.16.1
  jre/                   # Eclipse Temurin JRE 17 (Windows x64)
```

> **Note:** The bundled JRE is Windows x64 only. Linux/macOS users can use the bundled `auto-zap.sh` but need Java 11+ installed separately.

---

## Windows Installer

Download `Auto-ZAP-Setup.exe` from the [latest release](https://github.com/anubissbe/auto-zap/releases/latest).

The installer:
- Installs to `C:\Program Files\Auto-ZAP`
- Bundles OWASP ZAP 2.16.1 and Temurin JRE 17
- Adds `auto-zap.cmd` to the system PATH
- Creates Start Menu shortcuts
- Registers an uninstaller in Windows Programs & Features

After installation, run from any directory:

```cmd
auto-zap.cmd
auto-zap.cmd -Url http://localhost:3000
```

---

## Manual Installation (standalone scripts)

Download individual scripts from the [latest release](https://github.com/anubissbe/auto-zap/releases/latest):

### Linux / macOS

```bash
curl -LO https://github.com/anubissbe/auto-zap/releases/latest/download/auto-zap.sh
chmod +x auto-zap.sh
./auto-zap.sh
```

**Requirements:**
- `curl` and `jq` (pre-installed on most systems)
- Java 11+ (for local ZAP) **or** Docker (for container-based ZAP)

If ZAP is not installed, the script auto-downloads it to `~/.auto-zap/zap/`.

### Windows

```powershell
# Download the script
Invoke-WebRequest -Uri "https://github.com/anubissbe/auto-zap/releases/latest/download/auto-zap.ps1" -OutFile auto-zap.ps1

# Install ZAP and Java
winget install ZAP.ZAP
winget install EclipseAdoptium.Temurin.17.JRE

.\auto-zap.ps1
```

---

## Verifying Your Installation

Run a dry-run to verify everything works:

```bash
# Linux/macOS
./auto-zap.sh --dry-run

# Windows
.\auto-zap.ps1 -DryRun
```

This validates the environment (Java, ZAP, Docker) without running an actual scan.
