# Release Pipeline

The release pipeline (`.github/workflows/release.yml`) automates building and publishing releases when a version tag is pushed.

---

## Trigger

```yaml
on:
  push:
    tags:
      - 'v*'   # e.g., v1.6.0, v2.0.0-beta.1
```

---

## Pipeline Flow

```
ci (gate) ──► build (windows-latest) ──► release (ubuntu-latest)
```

### Job 1: CI Gate

Runs the full CI pipeline. All checks must pass before building.

### Job 2: Build (Windows)

Runs on `windows-latest`:

1. **Install NSIS** — `choco install nsis -y --version=3.10`
2. **Download OWASP ZAP** — `ZAP_2.16.1_Core.zip` with SHA-256 verification
3. **Download Temurin JRE** — `OpenJDK17U-jre_x64_windows_hotspot_17.0.18_8.zip` with SHA-256 verification
4. **Build installer** — Runs `build.ps1 -SkipDownload -SkipSign` (NSIS compilation)
5. **Verify installer** — Checks `dist/Auto-ZAP-Setup.exe` exists and reports size
6. **Create portable ZIP** — Bundles scripts + ZAP + JRE into `dist/Auto-ZAP-<version>-portable.zip`
7. **Upload artifacts** — Both EXE and ZIP with 1-day retention

### Job 3: Release

Runs on `ubuntu-latest`:

1. Downloads build artifacts from Job 2
2. Creates a GitHub Release with auto-generated release notes
3. Uploads all assets:
   - `Auto-ZAP-Setup.exe` — Windows installer
   - `Auto-ZAP-<version>-portable.zip` — Portable bundle
   - `auto-zap.ps1` — Standalone Windows script
   - `auto-zap.sh` — Standalone Linux/macOS script
   - `action.yml` — GitHub Action definition
   - Documentation files (`.pptx`, `.docx`)

---

## Security Hardening

The release pipeline includes several security measures:

| Measure | Implementation |
|---------|---------------|
| Action pinning | All actions pinned to commit SHAs |
| Checksum verification | SHA-256 for both ZAP and JRE downloads |
| Version pinning | JRE pinned to `17.0.18+8`, ZAP to `2.16.1`, NSIS to `3.10` |
| Least privilege | `contents: write` only on the release job |
| Injection prevention | `github.ref_name` passed via `env:` (not inline) |
| Version validation | Regex check against `^v\d+\.\d+\.\d+` |
| Asset validation | `fail_on_unmatched_files: true` on release action |
| Staging validation | Checks ZAP/JRE directories have files before ZIP creation |

---

## Creating a Release

```bash
git tag v1.7.0
git push origin v1.7.0
```

The pipeline runs automatically and creates a release at `https://github.com/anubissbe/auto-zap/releases/tag/v1.7.0`.

---

## Release Assets

Each release contains:

| Asset | Size | Description |
|-------|------|-------------|
| `Auto-ZAP-Setup.exe` | ~118 MB | Windows installer (ZAP + JRE bundled) |
| `Auto-ZAP-v*-portable.zip` | ~143 MB | Portable bundle (ZAP + JRE bundled) |
| `auto-zap.ps1` | ~200 KB | Standalone Windows script |
| `auto-zap.sh` | ~100 KB | Standalone Linux/macOS script |
| `action.yml` | ~10 KB | GitHub Action definition |
