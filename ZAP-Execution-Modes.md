# ZAP Execution Modes

Auto-ZAP supports two modes for running OWASP ZAP: local Java process and Docker container.

---

## Mode Selection

ZAP mode is determined automatically using this priority:

| Priority | Condition | Mode |
|----------|-----------|------|
| 1 | `--use-docker-zap` flag set | Docker |
| 2 | Local ZAP installation found | Local |
| 3 | Java available, no local ZAP | Auto-install + Local |
| 4 | Docker available | Docker |
| 5 | None of the above | Error with instructions |

---

## Local Mode

ZAP runs as a Java process using the ZAP JAR file.

### Search Paths (Linux/macOS)

Auto-ZAP searches these locations:
1. `$ZAP_HOME` environment variable
2. `$HOME/.auto-zap/zap/ZAP_*/`
3. `$HOME/.ZAP/`
4. `/usr/share/zaproxy/`
5. `/opt/zaproxy/`
6. `/snap/zaproxy/current/`
7. `zap.sh` on PATH

### Search Paths (Windows)

1. `$env:ZAP_HOME`
2. `C:\Program Files\ZAP\Zed Attack Proxy`
3. `C:\Program Files\OWASP\Zed Attack Proxy`
4. `C:\Program Files (x86)\ZAP\Zed Attack Proxy`
5. `$env:LOCALAPPDATA\Programs\ZAP`
6. `$env:USERPROFILE\ZAP`
7. `$env:USERPROFILE\scoop\apps\zap\current`
8. `C:\ProgramData\chocolatey\lib\zap\tools`
9. `$env:LOCALAPPDATA\ZAP`
10. `$env:APPDATA\ZAP`

### Auto-Install

If no local ZAP is found but Java is available, Auto-ZAP downloads the latest ZAP release from GitHub to `~/.auto-zap/zap/` and uses it for subsequent runs.

### Java Search (Windows)

Auto-ZAP searches for Java in:
1. `$env:JAVA_HOME\bin\java.exe`
2. System PATH
3. Program Files: Eclipse Adoptium, Oracle Java, Microsoft JDK, Zulu, BellSoft, Amazon Corretto, GraalVM
4. Scoop, SDKMAN, Jabba installations
5. Chocolatey packages

---

## Docker Mode

ZAP runs inside a Docker container.

| Setting | Value |
|---------|-------|
| Image | `ghcr.io/zaproxy/zaproxy:stable` |
| Container name | `auto-zap-<PID>` |
| Network | `host` (Linux) or port-mapped (Windows/macOS) |

Docker mode is used when:
- `--use-docker-zap` is explicitly set
- No local ZAP and no Java available
- Local ZAP installation is broken

---

## ZAP API Configuration

| Setting | Value |
|---------|-------|
| API port | 8090 (or next free port if occupied) |
| API key | Auto-generated UUID per session |
| Startup timeout | 120 seconds |

### Dynamic Port Allocation

If port 8090 is occupied, Auto-ZAP finds the next free port. This allows running multiple scans in parallel without conflicts.

---

## Scan Timeouts

| Phase | Baseline | Full Scan |
|-------|----------|-----------|
| Spider (traditional crawl) | 3 minutes | 10 minutes |
| Ajax Spider (JS rendering) | 2 minutes | 5 minutes |
| Active Scan (vulnerability testing) | 30 minutes | 60 minutes |
| ZAP startup | 2 minutes | 2 minutes |
| App health check | 3 minutes | 3 minutes |
