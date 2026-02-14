# Troubleshooting

Common issues and their solutions.

---

## "Could not detect a web application framework"

Auto-ZAP looks for: `package.json`, `manage.py`, `requirements.txt`, `pyproject.toml`, `*.csproj`, `pom.xml`, `build.gradle`, `artisan`, `wp-config.php`, `composer.json`, `Gemfile`, `go.mod`, `Cargo.toml`, `mix.exs`, `deno.json`, `bunfig.toml`, `Dockerfile`, `index.html`.

**Solutions:**
- Ensure you're in the correct project directory
- Create `.auto-zap.json` with `"command"` and `"port"`
- Use `--url` / `-Url` to scan an already-running app

---

## "Database required but not reachable"

Auto-ZAP detected a `DATABASE_URL` but can't connect.

**Solutions:**
- Start the database manually
- Install Docker: `winget install Docker.DockerDesktop` (Windows) or `apt install docker.io` (Linux)
- Update `DATABASE_URL` in your `.env` file
- Use `docker compose up -d` to start your services first

---

## "ZAP failed to start"

**Solutions:**
- Check Java: `java -version` (requires Java 11+)
- Use Docker mode: `--use-docker-zap` (Linux) or `-UseDockerZap` (Windows)
- Install ZAP manually: https://www.zaproxy.org/download/
- Check if port 8090 is in use (ZAP will try to find a free port, but check manually)

---

## "Port XXXX is in use"

The application port is already occupied.

**Solutions:**
- Use `--port` / `-Port` to specify a different port
- Set `PORT` in your `.env` file
- Kill the process using the port: `lsof -ti:3000 | xargs kill` (Linux) or `Stop-Process` (Windows)

Note: ZAP API port conflicts are handled automatically via dynamic port allocation.

---

## "App health check timed out"

Auto-ZAP waits 3 minutes for your app to start responding.

**Solutions:**
- Check if the app starts successfully when run manually
- Increase startup time by setting a custom health check URL: `"healthCheckUrl": "/health"` in `.auto-zap.json`
- Ensure the correct port is being used
- Check application logs for startup errors
- Try `--verbose` / `-VerboseLog` for detailed output

---

## "No reports generated"

The scan completed but no report files were created.

**Solutions:**
- Check ZAP started successfully (look for "ZAP started" in output)
- Ensure the target app was reachable during the scan
- Try `--verbose` for detailed scan output
- Check disk space

---

## PowerShell Execution Policy

Windows blocks script execution by default.

**Solutions:**

```powershell
# Option 1: Use the CMD launcher (bypasses policy)
.\auto-zap.cmd

# Option 2: Unblock the script
Unblock-File .\auto-zap.ps1
.\auto-zap.ps1

# Option 3: Bypass for this session
powershell -ExecutionPolicy Bypass -File .\auto-zap.ps1
```

---

## Docker Permission Denied (Linux)

```
Got permission denied while trying to connect to the Docker daemon socket
```

**Solutions:**

```bash
# Add your user to the docker group
sudo usermod -aG docker $USER
newgrp docker

# Or run with sudo
sudo ./auto-zap.sh
```

---

## GitHub Actions: "No files were found with the provided path"

Upload artifact warnings about missing `zap-report-*.html` or `zap-report-*.json`.

**Cause:** The scan step failed before generating reports.

**Solutions:**
- Check the scan step logs for the root cause
- Ensure the target app is reachable on the runner
- For self-referencing scans (scanning your own repo), use `dry-run: true` on push/PR

---

## Slow Scans

**Solutions:**
- Don't use `--full-scan` unless needed (baseline is usually sufficient)
- Reduce scope with `"exclude"` patterns in `.auto-zap.json`
- Use `--scan-mode api` for API-only projects (skips Ajax spider)
- Use `--scan-mode static` for static sites (passive analysis only)

---

## Getting Debug Output

Enable verbose logging for detailed information:

```bash
./auto-zap.sh --verbose
```

```powershell
.\auto-zap.ps1 -VerboseLog
```

This shows:
- Framework detection details
- All executed commands
- ZAP API requests and responses
- Port allocation decisions
- Auth configuration steps
