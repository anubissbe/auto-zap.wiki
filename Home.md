# Auto-ZAP Documentation

**Fully automated OWASP ZAP security scanner for web applications.**

Drop Auto-ZAP into any project and it detects your framework, starts your database, installs dependencies, launches your app, runs OWASP ZAP, and generates vulnerability reports — zero configuration required.

---

## Overview

Auto-ZAP is available as:

| Format | Use case |
|--------|----------|
| **GitHub Action** | `anubissbe/auto-zap@v1` in any workflow |
| **Portable ZIP** | Download, unzip, run on Windows — no install needed |
| **Windows Installer** | Full installer with ZAP + JRE bundled |
| **Standalone Scripts** | `auto-zap.sh` (Linux/macOS) or `auto-zap.ps1` (Windows) |

**Bundled Components:**
- OWASP ZAP 2.16.1
- Eclipse Temurin JRE 17.0.18+8 (Windows x64)

---

## Wiki Pages

### Getting Started
- [[Installation]] — All installation methods (GitHub Action, Portable ZIP, Installer, Manual)
- [[Quick Start]] — Run your first scan in under a minute

### Usage
- [[CLI Reference]] — Complete command-line parameters for both platforms
- [[GitHub Actions]] — Action inputs, outputs, and workflow examples
- [[Configuration File]] — `.auto-zap.json` schema and examples
- [[Authentication]] — Form, JSON, Bearer, and Auto-Auth scanning

### How It Works
- [[Scan Pipeline]] — The 12-step scan process explained
- [[Framework Detection]] — All 13 runtimes and 30+ frameworks
- [[Database Support]] — Auto-provisioning PostgreSQL, MySQL, MongoDB, Redis
- [[ZAP Execution Modes]] — Local JAR vs Docker, port allocation, API configuration
- [[Monorepo Support]] — Turborepo, Nx, pnpm/npm/yarn workspaces

### Reports & CI
- [[Reports]] — HTML, JSON, and SARIF output formats
- [[CI Pipeline]] — The 8-job CI pipeline explained
- [[Release Pipeline]] — Automated builds, portable ZIP, installer

### Reference
- [[Troubleshooting]] — Common issues and solutions
- [[Architecture]] — Internal design, cleanup, timeouts, port allocation
- [[Contributing]] — Building from source, running tests
